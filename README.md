# 128 Big Numbers Divisor Sum: Fastest Python

[![make.fun](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![rank](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/qsc985/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/rank.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![reward](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/qsc985/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/reward.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)

Computes sigma(X), the sum of all positive divisors, for up to 128 integers
up to 2^62 - 1. `main.py` (Python 3.13, standard library only) reads the
single `/input/<id>.in` file and writes `/output/<id>.out`; with no
`/input` it reads stdin and writes stdout for local testing.

Method: trial division by the primes below 1000, a deterministic
Miller-Rabin test for numbers below 2^64 (seven known bases), Pollard-Brent
factorization with restarts under a new constant when a cycle closes
without a factor, and sigma from the prime factorization as the product of
(p^(e+1) - 1) / (p - 1). Repeated inputs are cached.
