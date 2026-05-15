# 11 · Graphs

## When to recognize this pattern
- Explicit graph (adjacency list / matrix) or implicit graph (grid, word ladder)
- Connected components, islands
- Shortest path (unweighted → BFS; weighted → Dijkstra)
- Cycle detection
- Topological sort (dependency ordering)

## Core techniques
- BFS with deque for shortest path / level-by-level
- DFS with visited set for connectivity / cycle detection
- Union-Find for dynamic connectivity
- Topological sort: Kahn's (BFS in-degree) or DFS post-order
- For grids: 4-directional deltas `[(0,1),(0,-1),(1,0),(-1,0)]`

## Time/Space tradeoffs
| Approach | Time | Space |
|---|---|---|
| BFS / DFS | O(V + E) | O(V) |
| Dijkstra (binary heap) | O((V+E) log V) | O(V) |
| Union-Find | O(α(n)) per op | O(V) |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
