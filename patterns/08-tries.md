# 08 · Tries

## When to recognize this pattern
- Prefix search / autocomplete
- Word search in a board (with many words)
- "Does any word in the list start with X?"
- Replace O(n·L) hash lookups with O(L) trie lookups

## Core techniques
- Node: `children = {}` (or array of 26) + `is_end = False`
- Insert: walk/create nodes for each char, mark `is_end` at last
- Search: walk nodes; return False on missing char
- StartsWith: same as search but don't check `is_end`

## Time/Space tradeoffs
| Approach | Time (per op) | Space |
|---|---|---|
| Trie | O(L) | O(ALPHABET × total chars) |
| Hash set of words | O(L) average | O(total chars) |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
