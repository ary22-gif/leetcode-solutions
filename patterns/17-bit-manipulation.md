# 17 · Bit Manipulation

## When to recognize this pattern
- XOR to find the single non-duplicate (all others appear twice)
- Check / set / clear / toggle a specific bit
- Count set bits (Hamming weight)
- Powers of two checks
- Bitmask DP (subset enumeration)

## Core techniques
- `n & (n - 1)` — clears the lowest set bit (use to count set bits or check power of 2)
- `n & (-n)` — isolates the lowest set bit
- XOR properties: `a ^ a = 0`, `a ^ 0 = a`, commutative and associative
- Left/right shift: `1 << k` sets bit k; `n >> k` divides by 2^k
- Bitmask for subsets: iterate `mask` from `0` to `(1 << n) - 1`

## Time/Space tradeoffs
| Approach | Time | Space |
|---|---|---|
| Bit tricks (single pass) | O(n) | O(1) |
| Bitmask DP | O(2ⁿ · n) | O(2ⁿ) |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
