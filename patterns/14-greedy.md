# 14 · Greedy

## When to recognize this pattern
- Local optimal choice leads to global optimum (prove or trust it)
- Interval scheduling / activity selection
- "Jump game" reachability
- Minimum number of something (platforms, arrows, meetings)
- Always sort first; greedy usually follows naturally

## Core techniques
- Sort by start time, end time, or some derived key
- Maintain a running "reach" or "earliest end" variable
- Use a min-heap to track active intervals efficiently
- Greedy + proof: exchange argument (swapping two adjacent choices doesn't improve the answer)

## Time/Space tradeoffs
| Approach | Time | Space |
|---|---|---|
| Sort + single pass | O(n log n) | O(1) |
| With heap | O(n log n) | O(n) |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
