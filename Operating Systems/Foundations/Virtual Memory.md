## Virtual Memory

Every process sees the [memory layout](../../Software%20Engineering/Computer%20Architecture.md#process-memory-layout) (code, data, BSS, heap, stack) as if it owns one huge, contiguous block of memory starting near address `0`. This is an illusion maintained jointly by the OS and a piece of CPU hardware called the **MMU** (Memory Management Unit).

In reality:

- Physical RAM is limited and shared by **all** processes at once.
- The free frames available in RAM are scattered, not contiguous.
- The total memory demanded by all processes can exceed the physical RAM installed.

**Virtual memory** is the abstraction layer that hides all of this. It gives each process its own private **virtual address space** and translates the virtual addresses the program uses into real **physical addresses** in RAM at runtime.

Why this is useful:

- **Isolation / security:** A process can only name addresses inside its own space. It has no way to even express an address that points into another process's memory.
- **Simplicity:** Every program can be compiled as if it starts at the same fixed address. The compiler and linker never need to know where in RAM the program will actually be placed.
- **Overcommit:** Because virtual addresses are mapped lazily, processes can reserve far more memory than physically exists, as long as they don't use all of it at once.

### Pages and Frames

- The virtual address space is divided into fixed-size blocks called **pages** (commonly 4 KB on x86-64 and Linux, and 16 KB on Apple Silicon Macs and iOS devices).
- Physical RAM is divided into equally sized blocks called **frames**.
- Any virtual page can be placed in any physical frame. The seemingly contiguous pages of one process do **not** need to land in contiguous frames.

### Page Table

- Each process has its own data structure called Page Table, maintained by the OS that maps a **virtual page number → physical frame number**.
- Because the table is per-process, the *same* virtual address in two different processes maps to *different* frames. This is what makes isolation work.

### TLB (Translation Lookaside Buffer)

The page table is stored in RAM. If the MMU had to read it on every memory access, each load would first need extra RAM reads just to find the physical address. And it's more than one extra read: on 64-bit systems the page table is a tree several levels deep (4 on x86-64), so one lookup, called a **page-table walk**, can take several reads.

The fix is the same idea as the [CPU caches](../../Software%20Engineering/Computer%20Architecture.md#cpu-caches): the **TLB** is a small cache inside the MMU that holds recently used **virtual page → physical frame** translations.

```mermaid
flowchart LR
    VA["Virtual address"] --> T{"In TLB?"}
    T -->|hit| PA["Physical address"]
    T -->|miss| W["Walk page table"]
    W -->|page in RAM| F["Fill TLB"] --> PA
    W -->|not in RAM| PF["Page fault → OS"]
    PA --> C["CPU caches / RAM"]
```

On every memory access:

1. The CPU issues a virtual address. The MMU splits it into a **virtual page number** (the high bits) and an **offset** within the page (the low bits: 12 bits for 4 KB pages, 14 for 16 KB).
2. The MMU looks up the page number in the TLB.
   - **TLB hit:** the frame number comes back almost immediately.
   - **TLB miss:** the MMU walks the page table to find the entry, then stores it in the TLB for next time.
3. Frame number + offset gives the physical address, which goes to the CPU caches and RAM as usual. Only the page number is translated; the offset stays the same.
4. If the walk finds the page isn't in RAM (never touched, dropped, compressed, or swapped), the CPU raises a **page fault** and the OS takes over, as described in [One page fault, start to end](#one-page-fault-start-to-end) and [Reclaiming Memory](#reclaiming-memory-clean-dirty-compressed-and-swapped-pages).

Points worth knowing:

- The TLB is small (tens to a few thousand entries), but most accesses hit, thanks to the same locality that makes CPU caches work.
- **TLB reach** = entries × page size: how much memory the TLB can cover without missing. Bigger pages mean more reach. With 16 KB pages, each entry covers 4× as much memory as with 4 KB, which is one benefit of Apple's page size, and why servers running large databases use **huge pages** (2 MB or 1 GB).
- **Context switches:** TLB entries belong to one address space. When the CPU switches to another process, the OS either flushes the TLB, so the new process starts empty and pays for misses, or tags each entry with an address-space ID (**ASID** on ARM, **PCID** on x86) so entries from different processes can coexist. Switching between threads of the same process needs neither, because they share one page table.

### How XNU tracks an address space: vm_map, vm_object, vm_page

The page table is what the MMU reads, but it isn't the kernel's own record of what a process has mapped. XNU keeps that record in three structures, and fills the page table in from them one page at a time, on page faults.

Flow for one address: the address falls inside a vm_map entry → the entry points at a vm_object at some offset → the vm_object holds the vm_page (the physical frame) for that offset, if it's in RAM → the kernel writes that frame into the page table for the MMU.

```text
process
 └─ vm_map ───────────────────────────────── pmap (the page table the MMU walks)
     ├─ entry 0x100000000-0x100004000  r-x ─▶ vm_object of /usr/bin/app's vnode, offset 0
     ├─ entry 0x104a00000-0x144a00000  rw- ─▶ anonymous vm_object
     │                                          └─ vm_page at offset 0x8000 = frame 0x8a31
     └─ ...
```

#### vm_map and its entries

The vm_map is the kernel structure that lists every valid address range in one process. Each process has exactly one, and threads of the process share it. It holds:

- Entries: a sorted list of vm_map entries, one per range, plus a tree to find the entry for an address quickly.
- The pmap: XNU's name for this process's page table.
- Size: the total bytes of all entries, which is the process's virtual size.

A vm_map entry (`vm_map_entry`) describes one range, like `0x104a00000-0x144a00000` (1 GB from one `mmap()`). It holds:

- Start and end: page-aligned virtual addresses.
- Backing: a pointer to a vm_object, and the offset in it where this range starts, like offset `0x4000` when a file is mapped from byte 16384.
- Protection: the current access, like `rw-`, and the max protection, the most `mprotect()` may ever raise it to. A file opened read-only and mapped `MAP_SHARED` has max `r--`, so it can never be made writable.
- Inheritance: what `fork()` does with the range: share it with the child, give the child a copy-on-write copy (the default), or leave it out.
- Needs-copy: set while the range is copy-on-write and not yet written ([Copy-on-write](#copy-on-write-fork-and-map_private)).
- Tag: a label like `MALLOC_SMALL` or `Stack` that `vmmap` prints as the range's name.

Creating an entry only writes this bookkeeping. No frame is taken, no page-table entry is written and no file data is read, which is why `mmap()` of 1 GB returns at once. The entry's whole size counts toward virtual size right away.

#### How the vm_map fits with the page table

Both map virtual addresses, but they're for different readers:

- The vm_map is for the kernel. It describes ranges of any size: what backs them and what access is legal. The kernel reads it only during a page fault or a call like `mmap()`, `mprotect()` or `munmap()`.
- The page table is for the MMU. It has one entry per resident page: frame number, permission bits, and the dirty and accessed bits. The MMU reads it on every TLB miss.

The page table is a cache of the vm_map. It only has entries for pages that were touched and are still in RAM. The kernel can delete page-table entries whenever it wants, like when it reclaims a frame, because the next fault rebuilds them from the vm_map. The vm_map is the authority: an address with no vm_map entry is invalid, and touching it crashes.

XNU keeps them separate because the page-table format is set by the CPU (ARM64 and x86-64 differ), while the vm_map is the same on every CPU. The pmap layer is the only CPU-specific part.

#### vm_object

A vm_object is the kernel structure that holds the data behind a range, separate from any process that maps it. It holds:

- Resident pages: the vm_pages in RAM, each at an offset in the object, like a page at offset `0x8000`.
- Size: like 1 GB for the anonymous example above.
- Pager: where to get a page that isn't in RAM, and where to put one the kernel evicts. This is the part that makes an object file-backed or anonymous:
  - File-backed: the pager is the vnode pager for the file's vnode, the kernel structure for that file. Missing pages are read from the file, and dirty pages are written back to it. There's one such vm_object per file, attached to the vnode and shared by every process that maps the file ([One file mapped by two processes](#one-file-mapped-by-two-processes)). Its resident pages are that file's page cache, so `read()` and `mmap()` of the same file use the same frames.
  - Anonymous (heap, stack, `MAP_ANONYMOUS`): no file. A page never written is zero-filled on first touch. When the kernel evicts one, it goes to the compressor, and the compressor becomes the object's pager so the page can be found again.
- Shadow: for copy-on-write, a pointer to the vm_object this one was copied from. A page not found in this object is looked up in the shadow.
- Reference count: how many vm_map entries (and other holders, like a vnode) point at it. Two processes that map the same file point at one vm_object, so they share its frames.

#### vm_page

A vm_page is the kernel structure for one physical frame. XNU makes one for every frame at boot, so it always knows what each frame is doing. It holds:

- Frame: the physical page number, like `0x8a31`.
- Owner: the vm_object and offset whose data it holds, or none if it's free.
- Queue: the list it's on, which the kernel uses to pick what to evict:
  - free: holds nothing, ready to hand out.
  - active: used recently.
  - inactive: not used recently, next to be evicted.
  - speculative: read ahead from a file, not touched yet.
  - wired: can't be evicted, like kernel memory and pages locked with `mlock()`.
- State: dirty (must be saved before the frame is freed) and busy (being read in or written out, so other faults on it wait).

A kernel thread, the pageout daemon, moves pages from active to inactive and frees inactive ones as described in [Reclaiming Memory](#reclaiming-memory-clean-dirty-compressed-and-swapped-pages).

### One page fault, start to end

A process maps 1 GB of anonymous memory with `mmap()` (a POSIX call, see [POSIX](POSIX.md#memory)) and writes one byte:

```c
char *p = mmap(NULL, 1UL << 30, PROT_READ | PROT_WRITE, MAP_PRIVATE | MAP_ANONYMOUS, -1, 0); // 0x104a00000
p[0x8000] = 'x';
```

1. Map: the kernel adds a vm_map entry `0x104a00000-0x144a00000 rw-` pointing at a new, empty anonymous vm_object. Virtual size +1 GB, RSS +0.
2. Miss: the CPU issues `0x104a08000`. The TLB misses, the MMU walks the page table, finds no entry, and raises a page fault.
3. Find the entry: XNU's fault handler, `vm_fault()`, looks up the vm_map entry that covers `0x104a08000`. If no entry covers it, or the entry's protection doesn't allow a write, the process gets `EXC_BAD_ACCESS`, delivered as `SIGSEGV` (no entry) or `SIGBUS` (wrong access), and crashes.
4. Find the page: the offset in the vm_object is `0x8000`. The kernel looks for a vm_page at that offset in the object, then in its shadows.
5. Get a frame: there's none, so it takes a vm_page off the free queue, zero-fills it, and inserts it into the vm_object at `0x8000`. A file-backed object would ask the vnode pager to read those 16 KB from disk instead, and a compressed page would be decompressed.
6. Map the page: the kernel writes a page-table entry `0x104a08000 → frame 0x8a31, rw` into the pmap. RSS +16 KB.
7. Retry: the write instruction runs again, the walk succeeds, the TLB caches the translation, and the byte is written.

The rest of the 1 GB still has no frames and no page-table entries. Every other page pays its own fault on first touch.

What step 5 has to do depends on the page. `vm_stat` counts each kind system-wide:

- Zero fill: an anonymous page touched for the first time. No I/O.
- Page cache hit: the vm_page is already in the vm_object, because another process or a `read()` brought it in. Only step 6 runs. This is a **soft fault**, which Linux calls a minor fault.
- Page-in: read from the file on disk. This is a **hard fault**, which Linux calls a major fault, the slow kind.
- Decompression or swap-in: the page was evicted earlier.
- Copy-on-write: a write to a page that's shared read-only (below).

### One file mapped by two processes

Flow: `open()` gets the file's vnode → `mmap()` in each process adds a vm_map entry to that process's own vm_map → both entries point at the file's one vm_object → A's first touch of a page reads it from disk into that object → B's first touch finds it already there.

Process A and process B both map `/tmp/data.bin`:

1. Open: `open("/tmp/data.bin", O_RDONLY)` → `3` looks up the path and gets the file's vnode. The vnode is the kernel structure for one file, built from the file's on-disk metadata: its size, where its blocks are on disk, and its permissions. None of the file's contents are read. There's one vnode per file system-wide, so if another process already has the file open, the kernel reuses it.
2. Map: `mmap(NULL, 1 << 20, PROT_READ, MAP_SHARED, 3, 0)` adds a vm_map entry with its own address range and protection, like `0x104a00000` in A and `0x10c000000` in B. Both entries point at the same vm_object, the one attached to the vnode. The kernel creates it the first time the file is mapped or read, and after that each new entry just adds a reference to it.
3. A touches page 0: A's page table has no entry, so A faults. The kernel follows A's entry to the vm_object and doesn't find page 0. The vnode pager reads those 16 KB from disk into a frame and adds the frame to the object, and the kernel then fills in A's page-table entry. Only that page is read, not the whole file. This is a hard fault.
4. B touches page 0: B's page table has no entry either, because A's fault only filled in A's page table, so B faults too. The kernel follows B's entry to the same vm_object, finds page 0 already there, and fills in B's page-table entry with the same frame. Nothing is read from disk. This is a soft fault.

So a page fault means "this process's page table has no entry for this address", not "the data isn't in RAM". The vm_object answers the second question. If the page had been evicted between steps 3 and 4, B's fault would read it from disk again.

Why one vm_object per file and not one per entry: the vm_object is the cache of the file's contents. If each entry had its own object, A and B would each fault page 0 into a separate frame, and the RAM sharing would be lost. A write through a `MAP_SHARED` mapping in A also wouldn't show up in B. Apple calls this one shared set of pages per file, used by both `mmap()` and `read()`/`write()`, the Unified Buffer Cache (UBC).

What's per process and what's shared:

- Per process: the vm_map, its entries, and the page table.
- Shared by every process: the vnode, its vm_object, and the frames (vm_pages) in it.

This lines up with the page table. Two processes' page-table entries are different entries that can hold the same frame number. In the same way, two processes' vm_map entries are different entries that point at the same vm_object. The one exception is a private mapping that gets written: that process gets a shadow vm_object of its own, but it holds only the pages that process changed and sits in front of the shared one ([Copy-on-write](#copy-on-write-fork-and-map_private)).

### Virtual size vs RSS

The two numbers come from different structures. Virtual size is counted from the vm_map, RSS from the page table.

- Virtual size (`VSZ` in `ps`): the total size of all vm_map entries. It grows with `mmap()` and shrinks with `munmap()`. It's what the process has reserved, not what it uses. On macOS every process shows hundreds of GB, because each one maps the dyld shared cache (all system libraries in one file) and malloc reserves large ranges up front, so it says little about memory use.
- RSS, resident set size (`RSS` in `ps`): how many of the process's pages have a frame right now, counted from its page-table entries. It grows by one page per fault, and shrinks when the kernel reclaims or compresses a page, or the range is unmapped.
  - Shared frames count in every process that maps them, like the dyld shared cache or a file two processes map. So adding up RSS across processes overcounts.
  - Clean pages count, even though the kernel can drop them at any time.
  - Compressed pages don't count, since they no longer have their own frame. Under memory pressure RSS can drop while the process holds the same data.
- Footprint: dirty + compressed, from [Reclaiming Memory](#reclaiming-memory-clean-dirty-compressed-and-swapped-pages). Xcode's memory gauge and jetsam use this one, because it's the memory the kernel can't take back.

Following the 1 GB example:

| Step                              | Virtual size | RSS       | Footprint |
|-----------------------------------|--------------|-----------|-----------|
| `mmap()` 1 GB                     | +1 GB        | +0        | +0        |
| Write one byte                    | +1 GB        | +16 KB    | +16 KB    |
| Write every page                  | +1 GB        | +1 GB     | +1 GB     |
| Memory pressure compresses half   | +1 GB        | +512 MB   | +1 GB     |
| `munmap()`                        | +0           | +0        | +0        |

Two consequences:

- Overcommit: since an entry costs nothing until touched, `mmap()` and `malloc()` succeed for more than the RAM installed. The cost shows up at fault time. If no frame can be freed, the process is killed (jetsam on iOS, the OOM killer on Linux).
- `free()` doesn't always lower RSS: malloc returns large blocks with `munmap()`, but small blocks stay inside malloc's own ranges, so their frames stay resident.

### Copy-on-write: fork() and MAP_PRIVATE

Flow: `fork()` → the child gets its own vm_map whose entries point at the parent's vm_objects, marked needs-copy → the kernel makes those pages read-only in both page tables → the first write by either process faults → the kernel creates a shadow vm_object for the writer's entry, copies only that page into a new vm_page in it, and maps it writable → every page nobody writes stays shared.

- Right after `fork()`, the child's RSS shows all the shared frames, so parent + child RSS looks doubled. Frames are actually copied one page at a time, only as they're written.
- `MAP_PRIVATE` on a file works the same way. Reads come from the file's vm_object (the page cache). The first write to a page copies it into a shadow vm_object, which is anonymous, so the file never changes. This is how a program's initialized globals (the [Data](../../Software%20Engineering/Computer%20Architecture.md#data) section) work: they start as clean pages of the executable and turn into dirty anonymous pages when written.
- `MAP_SHARED` is the opposite: entries in both processes point at the same vm_object with no needs-copy, so writes land in the shared frames. Shared memory in [POSIX](POSIX.md#shared-memory) uses this.

### Reclaiming Memory: Clean, Dirty, Compressed, and Swapped Pages

When free frames run low, the OS has to take frames back from pages that already hold them. How expensive that is comes down to one question: **does an up-to-date copy of this page already exist somewhere else?**

The OS works through these options from cheapest to most drastic:

1. **Clean pages are dropped.** A clean page is identical to a copy on disk: executable code, read-only `mmap`'d files, file data read in and not modified. The OS frees the frame and clears the page-table entry. If the page is touched again, a page fault re-reads it from the disk.
2. **Dirty pages are compressed.** A dirty page has no up-to-date copy anywhere else. Either it was modified after loading, or it never had a backing file at all (heap and stack, called **anonymous** memory). Dropping it would lose data, so it has to be saved first. A dirty page backed by a file (e.g. a writable `mmap`) can be written back to that file and then dropped. Anonymous pages have nowhere to go, so the OS **compresses** them: several pages are packed into fewer frames, still in RAM. Getting one back costs a decompression, which is much faster than a disk read. macOS and iOS do this by default; Linux offers it through zswap and zram.
3. **Dirty pages are swapped.** If compression isn't enough, pages are written to a **swap** area on disk and their frames are freed. Touching one again triggers a page fault that reads it back from disk, the slowest path. On macOS, it's the already-compressed pages that get written out.
4. **Processes are killed.** When nothing else can be freed, the OS terminates a process to get its memory back. On Apple platforms this is **jetsam**, the kernel's memory-pressure killer: a subsystem in XNU (not a daemon) that kills the process in the lowest priority band, set by launchd and runningboardd, until enough memory is free. How often that happens depends on the platform:
   - Linux: the **OOM killer** picks the process with the highest OOM score and kills it.
   - iOS: jetsam kills often. iPhones don't swap at all (M-series iPads are the exception), so exceeding the memory limit means being killed.
   - macOS: ordinary apps have no fixed limit. Memory pressure pushes pages to compression and then swap, so the cost is slowdown, not termination. A process is killed only if it opted in to being reclaimed when idle (`EnablePressuredExit`, Sudden Termination), has an explicit jetsam limit (some Apple daemons), or swap itself runs out.

The hardware tracks what the OS needs here. Each page-table entry has a **dirty bit**, set by the MMU on the first write to the page, and an **accessed bit**, set on any use. The OS reads the dirty bit to decide whether a page can be dropped or must be saved, and the accessed bit to find cold pages to evict first.

| State      | Where the data lives                | Example                          | To free the frame          | To use it again            |
|------------|-------------------------------------|----------------------------------|----------------------------|----------------------------|
| Clean      | RAM, plus an identical copy in a file | App code, read-only `mmap`      | Just drop it               | Page fault, re-read file   |
| Dirty      | Only in RAM                         | Heap and stack pages after a write | Compress or swap it first | Already resident           |
| Compressed | RAM, packed with other pages        | A cold heap page                 | Swap it out (macOS)        | Page fault, decompress     |
| Swapped    | Swap area on disk                   | A long-idle heap page            | Already freed              | Page fault, disk read      |

**Why it matters**

Apple's **footprint** metric answers one question: *how much of this process's memory can the OS **not** take back immediately?*

- Clean pages: can be taken back instantly → not counted. The OS just drops them. Not entirely free: if the page is touched again, it costs a page fault and a re-read from disk. But since the OS can reclaim them the moment memory gets tight, clean pages can never be what runs the system out of RAM.
- Dirty and compressed pages: can't be taken back immediately → counted. The OS first has to compress them or write them to swap. On iOS, with no swap, the only way left may be killing the process.

So **footprint = dirty + compressed**. This is also why `mmap`ing read-only data is cheap: it stays clean, and one copy is shared across every process that maps it.

### Relation to Processes and Threads

This closes the loop with the earlier sections:

- **Each process** has its own virtual address space backed by its own page table → processes are isolated.
- A **context switch** between processes also switches the active page table (and the TLB is flushed or tagged so stale translations aren't reused).
- **Threads within the same process** share one page table, which is exactly why they share heap and global memory while still getting their own private stacks.

### Seeing it on macOS

- `vmmap <pid>` prints the vm_map: one line per entry with its tag, start-end, sizes, protection and share mode, like:

  ```text
  MALLOC_SMALL   104a00000-105200000   [ 8192K  1104K  1104K     0K] rw-/rwx SM=PRV
  ```

  The sizes are virtual, resident, dirty and swapped. `rw-/rwx` is protection / max protection. `SM=PRV` means private to this process (`COW` is copy-on-write, `SHM` is shared).
- `ps -o vsz,rss -p <pid>` prints virtual size and RSS in KB.
- `footprint <pid>` prints dirty + compressed memory, broken down by tag.
- `vm_stat` prints system-wide page counts for each vm_page queue (free, active, inactive, speculative, wired) and the count of each fault kind (zero fill, copy-on-write, pageins, decompressions).

On Linux the same ideas have different names: the vm_map is `mm_struct`, a vm_map entry is a `vm_area_struct` (listed in `/proc/<pid>/maps`), and a vm_page is `struct page`. Virtual size and RSS are `VmSize` and `VmRSS` in `/proc/<pid>/status`.
