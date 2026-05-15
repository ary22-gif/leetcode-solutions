# 07 · Trees

## When to recognize this pattern
- Any problem on a binary tree or BST
- Level-order traversal → BFS with a queue
- Path sums, depths, diameters
- Serialize / deserialize
- Lowest common ancestor

## Core techniques
- DFS recursive: pre/in/post-order
- BFS iterative: `from collections import deque; q = deque([root])`
- Return multiple values from recursion (height, is_valid, etc.)
- BST property: left < node < right — use for O(h) search/insert

## Time/Space tradeoffs
| Approach | Time | Space |
|---|---|---|
| DFS (balanced tree) | O(n) | O(h) stack |
| BFS | O(n) | O(w) queue where w = max width |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
