# Recursion

## Introduction

Recursion is a technique where a function calls itself to solve a smaller version of the same problem.

Key idea:

- Break a big problem into smaller subproblems of the same type.
- Stop at a "base case" that can be solved directly.
- Build the solution back up from those base cases.

## Designing a Recursive Function — Ground Rules

1. Define the BASE CASE (smallest input with a direct answer).
2. Handle the base case correctly (all results depend on it).
3. Consider GUARD CASES (branches that can't produce an answer).
4. Ensure PROGRESS toward the base case in each recursive call.
5. Combine the results of recursive calls to form the solution.
6. Optimize with memoization if subproblems repeat.

## Base Case vs Guard Case

Every stop in a recursive function is one of two kinds, depending on whether it returns a real answer.

- **Base Case:** the smallest case of the problem, where the correct answer is known directly without recursing further, such as `fib(1) = 1` or reaching the goal in a search.
- **Guard Case:** a check, usually at the start of a recursive function, that ends further exploration without recording or returning a real answer. It returns a "nothing here" value instead (`0`, `False`, `None`, `-1`). This includes out-of-bounds calls, blocked cells, negative input, running out of choices, and branches that can't reach the goal.

In graph traversals and decision trees, a guard case that cuts off a branch not worth exploring further is labeled `Guard case (prune)`.

---

## Example: Escaping a Maze (with guard case)

The input is a 2D grid where `0` is open and `1` is a wall. Starting at `start`, the function explores the maze by moving up, down, left or right, and returns `True` if it can reach `end`.

```python
def has_path(maze, start, end):
    rows, cols = len(maze), len(maze[0])
    visited = set()

    def dfs(r, c):
        # Guard case: out of bounds, hit a wall, or already visited.
        if not (0 <= r < rows and 0 <= c < cols) or maze[r][c] == 1 or (r, c) in visited:
            return False

        # Base case: reached the exit.
        if (r, c) == end:
            return True

        visited.add((r, c))

        # Recursive step: explore down, up, right and left.
        return dfs(r + 1, c) or dfs(r - 1, c) or dfs(r, c + 1) or dfs(r, c - 1)

    return dfs(*start)

maze = [
    [0, 0, 1, 0],
    [1, 0, 1, 0],
    [1, 0, 0, 0],
    [0, 1, 1, 0],
]

print(has_path(maze, (0, 0), (3, 3)))  # True: base case reached.
print(has_path(maze, (0, 0), (3, 0)))  # False: (3, 0) is walled in, every branch ends at a guard case.
```

`visited` stops the search from walking in circles, so each open cell is explored at most once and time is O(rows × cols).

---

## Summary

- Recursion works by breaking a problem into smaller instances.
- Always define:
  - BASE CASE → smallest case, answer known directly.
  - PROGRESS → recursive step reduces the problem.
- If recursion recomputes the same subproblems, consider memoization or bottom-up dynamic programming.

Pattern:

```python
def recursive_function(params):
    if <guard condition>:          # Guard case (if needed)
        return <sentinel/0/None>
    if <base case>:
        return <direct answer>
    return combine( recursive_function(smaller_params) )
```
