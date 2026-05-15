# 01 · Arrays & Hashing

## When to recognize this pattern
- Need O(1) lookup / membership test
- Counting frequencies, finding duplicates, grouping by a key
- "Two sum"-style: is complement present?
- Any problem asking for unique elements or anagram grouping

## Core techniques
- `collections.Counter` / `defaultdict` for frequency maps
- Hash set for O(1) membership (`seen = set()`)
- Sorting as a cheaper alternative when O(n log n) is acceptable
- Prefix sum array for range-sum queries

## Time/Space tradeoffs
| Approach | Time | Space |
|---|---|---|
| Hash map | O(n) | O(n) |
| Sort first | O(n log n) | O(1) or O(n) |
| Prefix sum | O(n) build, O(1) query | O(n) |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
