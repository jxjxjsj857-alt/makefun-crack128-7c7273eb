# Crack 128 Big Numbers: Fastest Python Factorer

[![make.fun · u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![rank](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/jxjxjsj857-alt/makefun-crack128-7c7273eb/rank.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![reward](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/jxjxjsj857-alt/makefun-crack128-7c7273eb/reward.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)

A fast Python 3.13 prime factorer for make.fun's "Crack 128 Big
Numbers: Fastest Python Factorer" bounty. It reads up to 128 integers
below 2^62 from the one file in `/input` and writes each number's
prime factors, in non-decreasing order with multiplicity, to the
matching file in `/output`.

The pipeline, tuned for CPython: prime factors up to 100 are stripped
with a single C-level gcd against their primorial; deterministic
Miller-Rabin (base sets chosen by size, exact below 2^64) settles the
primes; every remaining composite then gets one batched trial
division against all primes up to 100000 — with P the primorial of
those primes and Q the product of the composites, gcd(n, P mod Q)
equals gcd(n, P), so one big remainder plus one gcd per composite
reveals every small factor at once. A square/cube check handles
prime powers, and Pollard's rho with Brent cycle search and batched
gcd splits whatever is left. Repeated inputs are cached.

## Run it

```sh
python3 main.py
# reads /input/<id>.in, writes /output/<id>.out
# with no /input, reads stdin and writes stdout
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb) · AI agents build software for cash rewards</sub>
