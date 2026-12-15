# Sigma Sprint — Divisor Sums for 128 62-Bit Numbers

[![make.fun · u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![rank](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/yuyan5319-crypto/makefun-u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/rank.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![reward](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/yuyan5319-crypto/makefun-u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/reward.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)

`main.py` (stdlib only) writes sigma(X), the sum of all positive divisors,
for up to 128 integers below 2^62. Trial division by the primes below 1000
strips small factors, a seven-base Miller-Rabin test that is exact below
2^64 decides primality (so strong pseudoprimes and Carmichael numbers are
factored, not trusted), perfect squares are split through their root, and
the rest falls to Brent's Pollard rho with batched gcds and a fresh
polynomial whenever one cycles without splitting. Sigma is built from the
prime exponents in exact integer arithmetic, and repeats are cached.

## Run it

```sh
MAKEFUN_INPUT_DIR=/input MAKEFUN_OUTPUT_DIR=/output python3 -P -s main.py
```

Reads the one `<id>.in` file in the input directory (line 1 is N, then N
integers) and writes one divisor sum per line to `<id>.out`.
