# 128 Big Numbers Divisor Sum: Fastest Python

[![make.fun](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063.svg)](https://make.fun/c/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![rank](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/rank.svg)](https://make.fun/c/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![reward](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/reward.svg)](https://make.fun/c/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)

Computes sigma(X), the sum of all positive divisors, for up to 128
integers up to 2^62 - 1, in `main.py` (Python 3.13, standard library
only). It reads the single `.in` file from `MAKEFUN_INPUT_DIR`
(default `/input`) and writes the matching `.out` file to
`MAKEFUN_OUTPUT_DIR` (default `/output`), one exact integer per line.

Method: trial division by the primes below 1000, a deterministic
Miller-Rabin test (the seven bases proven for n < 2^64), Pollard's rho
with Brent's cycle search and batched gcds (retrying with the next
polynomial constant when a cycle closes without a factor), a perfect
square shortcut, and sigma from the prime factorisation as the product
of (p^(e+1) - 1) / (p - 1) in exact big integers. Repeated inputs are
answered from a cache.
