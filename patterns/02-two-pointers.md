# 02 · Two Pointers

## When to recognize this pattern
- Sorted array + find pair/triplet with a target sum
- In-place removal or partitioning ("remove duplicates", "move zeroes")
- Palindrome check on a string/array
- Merging two sorted arrays

## Core techniques
- `left, right = 0, len(arr) - 1` — converging pointers
- `slow, fast = 0, 0` — same-direction pointers (Floyd-style)
- Shrink the window based on which pointer controls the constraint

## Time/Space tradeoffs
| Approach | Time | Space |
|---|---|---|
| Two pointers (sorted) | O(n) | O(1) |
| Naive nested loop | O(n²) | O(1) |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
