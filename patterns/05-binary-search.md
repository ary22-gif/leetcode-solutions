# 05 · Binary Search

## When to recognize this pattern
- Sorted array — find target or insertion point
- "Minimum/maximum value that satisfies condition X" → binary search on the answer
- Rotated sorted array
- Search in 2D sorted matrix

## Core techniques
- Classic: `lo, hi = 0, len(arr) - 1; mid = (lo + hi) // 2`
- Left-boundary search: move `hi = mid` when condition met
- Right-boundary search: move `lo = mid + 1` when condition met
- Binary search on answer space: define `feasible(mid)` predicate

## Time/Space tradeoffs
| Approach | Time | Space |
|---|---|---|
| Binary search | O(log n) | O(1) |
| Linear scan | O(n) | O(1) |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
