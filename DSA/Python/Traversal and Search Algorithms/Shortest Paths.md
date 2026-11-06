# Shortest Paths

## Dijkstra's Algorithm

Dijkstra's algorithm finds the shortest path from one source node to every other reachable node in a weighted graph with non-negative edges.

### Core Idea

- Keep the best known distance to each node in `distances`. Start the source at `0` and every other node at `infinity`.
- Keep a `min_heap` of `(distance, node)` candidates, initialized to `[(0, source)]`. It always hands back the cheapest route that has been discovered but not yet explored.
- Pop the cheapest candidate, `(current_distance, current_node)`. That distance is final, and the node is now **settled**.
- **Relax** every edge out of the settled node. Relaxing an edge means testing whether routing through the settled node gives its neighbour a shorter route than the one already recorded, and taking the shorter one if so(Relaxing as in lowering the supposed distance). For an edge `current_node -> v` with weight `w`: if `current_distance + w < distances[v]`, update `distances[v]` and push `(distances[v], v)` onto the heap.
- A node is pushed once per improvement, so the heap can hold several entries for it. Only its first pop settles it; later entries are **stale** and are skipped.
- Stop when the heap is empty. Any node still at `infinity` is unreachable from the source.

#### Why the Popped Distance Is Final

`current_distance` is the smallest distance in the heap, and any unsettled node can only be reached through a node sitting in the heap.

Take any other path from the source to `current_node`. Somewhere along it the path steps from a settled node to an unsettled one; call that node `y`. Because `y` was reached by relaxing an edge out of a settled node, `y` is already in the heap, so its distance is at least `current_distance`. The remainder of the path from `y` onward only adds non-negative weight. The whole path therefore costs at least `current_distance` and cannot improve on it.

The argument depends entirely on weights being non-negative. One negative edge would let a later path subtract from an already-larger distance and undercut a node that had been settled, which is why [Bellman-Ford](#bellman-ford-algorithm) is needed there instead.

#### Stale Heap Entries

A cheaper route to a node can turn up after a worse one was already queued. Rather than search the heap and update the old entry, the old entry is left alone and discarded on pop: if `current_distance > distances[current_node]`, a better route already settled that node, so skip it without relaxing its edges. This is what makes a node's edges get relaxed exactly once.

Source is `A`:

```mermaid
graph LR
    A -->|5| B
    A -->|6| C
    A -->|20| X
    C -->|0| B
    C -->|4| X
```

| Popped | What happens | `distances` (A, B, C, X) | Heap after |
| --- | --- | --- | --- |
| — | Initial state | 0, inf, inf, inf | `(0, A)` |
| `(0, A)` | `A->B`, `A->C` and `A->X` all improve on `infinity` | 0, 5, 6, 20 | `(5, B)`, `(6, C)`, `(20, X)` |
| `(5, B)` | `B` settles at 5; it has no outgoing edges | 0, 5, 6, 20 | `(6, C)`, `(20, X)` |
| `(6, C)` | `C->B` gives `6 + 0 = 6`, no better than 5. `C->X` gives `6 + 4 = 10`, better than 20 | 0, 5, 6, 10 | `(10, X)`, `(20, X)` |
| `(10, X)` | Matches `distances[X]`, so `X` settles at 10 | 0, 5, 6, 10 | `(20, X)` |
| `(20, X)` | `20 > 10`, stale. Skipped, so `X`'s edges are never relaxed a second time | 0, 5, 6, 10 | empty |

`X` was queued at 20 before the cheaper route through `C` existed, and both of its entries stayed in the heap until popped.

### When to Use

- Use for graphs with non-negative edge weights. If the graph has negative edge weights, use Bellman-Ford instead.
- Works on both directed graphs and undirected graphs.
- Use an adjacency list plus a min-heap for efficient implementation.

### Directed vs Undirected Graphs

- In a directed graph, each edge only relaxes in its stored direction: `A -> B`.
- In an undirected graph, treat each edge as two directed edges: `A -> B` and `B -> A`.

### Implementation

```python
import heapq

# graph is an adjancency list where graph[node] = List of (neighbour, weight)
def dijkstra(graph, source):
    # distances[node] is distance from source node
    distances = {node: float("inf") for node in graph}
    distances[source] = 0

    min_heap = [(0, source)]

    while min_heap:
        current_distance, current_node = heapq.heappop(min_heap)

        # From an earlier iteration, we have a shorter distance for reaching `current_node`
        # So there is no point in considering the prospect of reaching current_node 
        # from this larger distance and further explore it's neighbours
        # This makes it so that a node's neighbours are only explored once, when it is popped from the heap as the smallest distance from source to that node
        if current_distance > distances[current_node]:
            continue

        for neighbor, weight in graph[current_node]:
            # Relaxing the edge
            new_distance = current_distance + weight
            # If this new_distance from source to this neighbour is lesser than our recorded distance for the neigbour
            if new_distance < distances[neighbor]:
                # Update the smallest distance to this neighbour node
                distances[neighbor] = new_distance 
                # Add this reachable neighbour node and its shortest distance from source in min_heap
                heapq.heappush(min_heap, (new_distance, neighbor)) 

    return distances
```

### Complexity

- **Time: `O(V + E log V)`**

  - Initializing distances takes `O(V)`.
  - Each edge is examined once, from a settled node to its neighbour.
  - Each successful relaxation adds an entry to the heap, giving at most `O(E)` pushes and pops.
  - The heap holds at most `O(E)` entries, so each push or pop costs `O(log E)`, giving `O(E log E)` overall.
  - For a simple graph, `E = O(V²)`, so `log E = O(log V)`. Thus, the total time complexity is `O(V + E log V)`.

- Space: `O(V + E)`: `O(V)` for distances, plus `O(E)` for the heap, which can hold one entry per successful relaxation. The graph storage is extra.

## Bellman-Ford Algorithm

Bellman-Ford finds the shortest path from one source node to every other reachable node in a weighted graph, including graphs with negative edge weights. It can also detect negative-weight cycles reachable from the source.

### Core Idea

- Keep the best known distance to each node.
- Start the source at distance `0` and every other node at `infinity`.
- Repeatedly scan every edge. One complete scan is called a **pass**.
- For each edge `u -> v` with weight `w`, relax it: if `distances[u] + w < distances[v]`, update `distances[v]`.
- Only relax edges whose starting node is reachable from the source.
- A node's distance can improve across multiple passes; processing it once does not finalize its distance.
- Run at most `V - 1` passes, where `V` is the number of vertices.
- If a full pass makes no updates, stop early: no further relaxation can improve the distances.

#### Why `V - 1` Passes?

Without a reachable negative-weight cycle, a shortest path can be chosen without repeating any vertex. With `V` vertices, such a path uses at most `V - 1` edges.

After pass `k`, every shortest path that needs at most `k` edges has been accounted for. Therefore, `V - 1` passes are enough to find all finite shortest distances.

Updates happen immediately within a pass, so a favorable edge order can propagate improvements through several edges in the same pass. `V - 1` is the upper bound, not a requirement to always run every pass.

#### Detecting a Negative-Weight Cycle

A negative-weight cycle is a cycle whose edge weights add up to a negative number. Repeating it keeps reducing the path cost, so there is no finite shortest distance to nodes on the cycle or reachable from it.

After the `V - 1` passes, scan the edges once more. If an edge from a reachable node can still be relaxed, a negative-weight cycle is reachable from the source.

A negative cycle in an unreachable part of the graph does not affect this source's shortest paths. The implementation below raises an error if it finds a reachable negative cycle.

### When to Use

- Use it when negative edge weights may exist or you need to detect a negative-weight cycle reachable from the source.
- For graphs with only non-negative weights, [Dijkstra's algorithm](#dijkstras-algorithm) is generally faster.
- Use an adjacency list. Each pass walks every node and relaxes its outgoing edges. Unlike [Dijkstra's algorithm](#dijkstras-algorithm) there is no cheapest-next node to select, so no heap is needed.

### Directed vs Undirected Graphs

- In a directed graph, each edge only relaxes in its stored direction: `A -> B`.
- In an undirected graph, store each edge in both directions: `A -> B` and `B -> A`.
- A reachable negative undirected edge allows repeated travel back and forth with a negative total cost. Under the usual shortest-path rules that allow repeated edges, this means no finite shortest distance exists for nodes reachable from that edge.

### Implementation

`graph` is an adjacency list where `graph[node]` is a list of `(neighbour, weight)` pairs. Every vertex must be a key, including isolated ones, which map to an empty list. `distances` is built from the keys, so a vertex that only ever appears as a neighbour would be missing from the result.

```python
def bellman_ford(graph, source):
    distances = {node: float("inf") for node in graph}
    distances[source] = 0

    # A shortest path has at most V-1 edges, assuming no reachable negative cycle.
    # So we only need V-1 iterations to expand outward from the source
    # and find the lowest possible distance to every reachable vertex.
    # After i iterations, every path that uses at most i edges is guaranteed to have been found.
    for _ in range(len(graph) - 1):
        updated = False

        for start in graph:
            # Nothing to propagate from a node that is not yet reachable.
            if distances[start] == float("inf"):
                continue
            
            # Relaxing edges with neighbours
            for end, weight in graph[start]:
               
                new_distance = distances[start] + weight

                if new_distance < distances[end]:
                    distances[end] = new_distance
                    updated = True

        # If nothing was updated in this iteration, don't do further iterations
        if not updated:
            break

    # Any further improvement means a reachable negative-weight cycle exists.
    for start in graph:
        if distances[start] == float("inf"):
            continue
        
        # Relaxing edges with neighbours
        for end, weight in graph[start]:
            new_distance = distances[start] + weight

            if new_distance < distances[end]:
                raise ValueError("Negative-weight cycle reachable from source")

    return distances
```

#### Example Walkthrough

A pass visits nodes in the order they appear in `graph`, here `C`, `B`, `A`, `D`. That order is deliberately unfavourable: some edges are relaxed before their starting node has received an improved distance, so those improvements only propagate in later passes.

| State | A | B | C | D |
| --- | --- | --- | --- | --- |
| Initial | 0 | infinity | infinity | infinity |
| After pass 1 | 0 | 4 | 5 | infinity |
| After pass 2 | 0 | 4 | 2 | 8 |
| After pass 3 | 0 | 4 | 2 | 5 |

The shortest route to `D` is `A -> B -> C -> D`, with total cost `4 + (-2) + 3 = 5`. The extra cycle-detection scan finds no further improvement. Any unreachable node would retain distance `infinity`.

### Complexity

- **Time: `O(V(V + E))` in the worst case for this implementation**, where `V` is the number of vertices and `E` is the number of edges.

  - Initializing distances takes `O(V)`.
  - Each pass visits all `V` vertices and examines up to `E` outgoing edges. Each relaxation takes `O(1)`, so a full pass takes `O(V + E)`.
  - The relaxation loop runs at most `V - 1` passes, giving `O((V - 1)(V + E))`.
  - The final negative-cycle check scans the vertices and their reachable outgoing edges once more, taking `O(V + E)`. Including initialization, the total is `O(V(V + E))`.
  - When `E` grows at least proportionally to `V`, as in a connected graph, `V + E = O(E)`. This simplifies the total to the usual **`O(VE)`** bound. Scanning a flat edge list instead also gives `O(VE)` for the repeated passes, plus `O(V)` initialization.
  - **Early stopping:** If the loop finishes after `k` passes, the total is `O(V + (k + 1)(V + E))`, including the final cycle check. If the first pass makes no updates, this becomes `O(V + E)`.

- **Space: `O(V)` auxiliary space**, plus `O(V + E)` for the adjacency list.

  - The `distances` dictionary stores one entry per vertex, taking `O(V)`.
  - The remaining variables take `O(1)` space; no heap or separate distance table for each pass is needed.

## A* Search Algorithm

> 📝 Note yet to be covered.
