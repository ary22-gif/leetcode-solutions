# 09 · Heap / Priority Queue

## When to recognize this pattern
- "Top K" elements (largest, smallest, most frequent)
- Streaming median
- K-way merge of sorted lists
- Dijkstra's shortest path
- Task scheduling

## Core techniques
- Python `heapq` is a min-heap: `heapq.heappush(h, val)`, `heapq.heappop(h)`
- Max-heap trick: negate values `heapq.heappush(h, -val)`
- Heap of tuples: `(priority, data)` — Python compares lexicographically
- `heapq.nlargest(k, iterable)` / `heapq.nsmallest(k, iterable)` for one-shot queries

## Time/Space tradeoffs
| Approach | Time | Space |
|---|---|---|
| Heap of size K | O(n log k) | O(k) |
| Full sort | O(n log n) | O(n) |
| Quickselect | O(n) avg | O(1) |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
