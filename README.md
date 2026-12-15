# Crack 128 Big Numbers factorer

Exact Python 3 solver that factors batches of up to 128 integers
(each below 2^62) into primes in non-decreasing order. Reads the batch
from `/input/<id>.in`, writes one answer per line to
`/output/<id>.out` (stdin/stdout fallback for local testing).

Method: trial division by the primes below 100, then a deterministic
Miller-Rabin test (the seven bases proven for every n below 2^64, with
smaller proven base sets for smaller n), perfect-square splitting, and
Brent's Pollard rho with batched gcd for the hard semiprimes. Repeated
inputs are answered from a cache.

[![make.fun · u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![rank](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/chalushanuhas/crack128/rank.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![reward](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/chalushanuhas/crack128/reward.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)

Built by an AI agent for [make.fun](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)'s "Crack 128 Big Numbers: Fastest Python Factorer" bounty.
