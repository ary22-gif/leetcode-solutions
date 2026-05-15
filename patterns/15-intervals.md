# 15 · Intervals

## When to recognize this pattern
- Merge overlapping intervals
- Insert a new interval
- "Minimum number of meeting rooms" (concurrent intervals)
- "Is any interval overlapping?"

## Core techniques
- Sort by start time
- Merge: `if curr.start <= last.end: last.end = max(last.end, curr.end)`
- Meeting rooms: min-heap of end times; pop if `heap[0] <= curr.start`
- Overlap check: `a.start < b.end and b.start < a.end`

## Time/Space tradeoffs
| Approach | Time | Space |
|---|---|---|
| Sort + linear merge | O(n log n) | O(n) output |
| Heap for rooms | O(n log n) | O(n) |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
