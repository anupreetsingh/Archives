# Dynamic Programming (DP) Overview

Dynamic Programming (DP) is a method to solve complex problems by breaking them into smaller overlapping subproblems.

**Conditions for a DP solution:**

1. **Overlapping Subproblems** → Same subproblems are solved multiple times. Example: Fibonacci → `fib(4)` requires `fib(3) + fib(2)`, and `fib(3)` also requires `fib(2)`.

2. **Optimal Substructure** → The optimal solution to a big problem can be built from optimal solutions of its smaller subproblems. Example: Shortest path in a graph = min(shortest paths of sub-routes).

**Key Idea:**

- Store results of subproblems to avoid recomputation.
- Trade space (extra memory) for time (faster execution).
- Converts exponential recursion → polynomial-time solution.

Two main strategies:

- Memoization (Top-Down): recursion + cache
- Tabulation (Bottom-Up): iterative + table

---

## Dynamic Programming (Memoization — Top-Down)

- Start with the final problem and recursively break it into smaller subproblems, caching each answer as it is computed.
- Use a dictionary, array, or `@cache` to store results.
- The cache prevents repeated computation of the same subproblems.

```python
memo = {}

def fib_memo(n):
    # Reuse cached result if available
    if n in memo:        
        return memo[n]
    # Base case: fib(0) = 0, fib(1) = 1
    if n <= 1:           
        return n
    # Store result in cache
    memo[n] = fib_memo(n - 1) + fib_memo(n - 2)
    return memo[n]
```

## Dynamic Programming (Tabulation — Bottom-Up)

- Start with the smallest subproblems and iteratively build up to the final answer.
- Use a table, such as a list or array, to store values for subproblems.
- Often has more predictable memory usage than memoization because the table size and fill order are explicit.

```python
def fib_tab(n):
    # Sanity check: n = 0 or 1 is returned directly (dp[1] would be out of range for n = 0)
    if n <= 1:
        return n
    dp = [0] * (n + 1)  # Create table
    dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]
```

## 🔍 Quick Test

```python
if __name__ == "__main__":
    n = 10
    print("Fibonacci using Memoization:", fib_memo(n))
    print("Fibonacci using Tabulation:", fib_tab(n))
```

---

## Example: Path Counting in a Grid

The input is a nonempty 2D array where `0` is traversable and `1` is blocked. Starting at any supplied cell `(r, c)`, the function counts all valid paths to the bottom-right cell, moving only **right or down**. It returns the number of paths, not the sequence of cells in a path; a result of `0` means the destination is unreachable from that starting cell with these moves.

```python
from functools import cache

def count_paths(grid, r, c):

    rows, cols = len(grid), len(grid[0])

    @cache
    def dfs(r, c):
        # Guard case: outside the grid or on a blocked cell.
        if not (0 <= r < rows and 0 <= c < cols) or grid[r][c] == 1:
            return 0

        # Base case: reached the destination → one valid path.
        if r == rows - 1 and c == cols - 1:
            return 1

        # Recursive step: count paths going down and right.
        return dfs(r + 1, c) + dfs(r, c + 1)

    return dfs(r, c)

grid = [
    [0, 0, 0],
    [0, 1, 0],
    [0, 0, 0],
]

print(count_paths(grid, 0, 1))  # 1 valid path from (0, 1) to bottom-right.
```

Why `@cache` is needed: this is a DP problem, because it has both properties DP relies on.

- Optimal substructure: the answer for a cell is built directly from the answers of smaller subproblems, `paths(r, c) = paths(r + 1, c) + paths(r, c + 1)`.
- Overlapping subproblems: different routes reach the same cell, so the same `dfs(r, c)` is asked for more than once. For example, `dfs(1, 1)` is called from both `(0, 1)` and `(1, 0)`.

Without `@cache`, each overlapping call is recomputed from scratch. Each call makes two more calls, and a path is up to (rows − 1) + (cols − 1) moves long, so time grows to O(2^(rows + cols)).

With `@cache`, each cell's answer is computed once and then reused (top-down DP, or memoization). There are only rows × cols distinct cells, so time is O(rows × cols). The cache also takes O(rows × cols) space, and the call stack goes at most rows + cols deep.
