# 10 · Backtracking

## When to recognize this pattern
- Generate all subsets, permutations, or combinations
- Constraint satisfaction (N-Queens, Sudoku)
- Word search on a grid
- "All possible ways to…"

## Core techniques
- Recursive `dfs(start, path)` — append, recurse, pop
- Pruning: check constraints before recursing
- Avoid duplicates: sort input + skip `if i > start and arr[i] == arr[i-1]`
- Use a `visited` set or in-place marking for grid problems

## Time/Space tradeoffs
| Problem | Time | Space |
|---|---|---|
| Subsets of n elements | O(2ⁿ) | O(n) stack |
| Permutations of n | O(n!) | O(n) stack |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
