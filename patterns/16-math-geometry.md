# 16 · Math & Geometry

## When to recognize this pattern
- Modular arithmetic, GCD/LCM
- Prime sieve, factorial, combinatorics
- Geometry: area, points on a line, rectangle overlap
- Number theory: power of 2/3, count digits, reverse integer

## Core techniques
- `math.gcd(a, b)` — use for LCM too: `a * b // gcd(a, b)`
- Sieve of Eratosthenes for primes up to N
- Fast exponentiation: `pow(base, exp, mod)`
- Cross product for collinearity / orientation of points
- Careful with integer overflow in non-Python languages (not an issue in Python)

## Time/Space tradeoffs
| Approach | Time | Space |
|---|---|---|
| Sieve of Eratosthenes | O(n log log n) | O(n) |
| GCD (Euclidean) | O(log min(a,b)) | O(1) |

## Problems solved
| # | Title | Difficulty | Date | Peeked |
|---|---|---|---|---|
