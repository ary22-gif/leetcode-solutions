# 03 · Sliding Window

## When to recognize this pattern
- Contiguous subarray / substring with a constraint (max sum, at most k distinct, etc.)
- "Longest" or "shortest" subarray satisfying some condition
- Fixed-size window averages / max

## Core techniques
- Variable window: expand `right`, shrink `left` when constraint violated
- Fixed window: slide both pointers together
- `collections.Counter` or `defaultdict` to track window state
- Two-pointer variant: `right - left + 1` is current window size

## Time/Space tradeoffs
| Approach | Time | Space |
|---|---|---|
| Sliding window | O(n) | O(k) where k = distinct elements |
| Naive O(n²) subarrays | O(n²) | O(1) |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
