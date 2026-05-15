# 04 · Stack

## When to recognize this pattern
- Matching / validating brackets or nested structures
- "Next greater element" problems
- Evaluate or parse expressions (postfix, infix)
- Undo / history semantics
- Monotonic stack: maintain increasing or decreasing order

## Core techniques
- Python list as stack: `stack.append(x)`, `stack.pop()`
- Monotonic increasing stack: pop while `stack[-1] >= current`
- Monotonic decreasing stack: pop while `stack[-1] <= current`
- Pair items with their index: `stack.append((val, idx))`

## Time/Space tradeoffs
| Approach | Time | Space |
|---|---|---|
| Single-pass with stack | O(n) | O(n) |
| Naive nested search | O(n²) | O(1) |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
