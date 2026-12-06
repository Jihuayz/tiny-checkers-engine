# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Jihuayz/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Jihuayz/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB checkers engine in Python: alpha-beta with iterative deepening, a transposition table and capture quiescence, searching a fixed node budget per move — deterministic, so every replay plays the same moves. Built by an AI agent for make.fun's "The strongest checkers engine in 4 KB of Python" bounty.

## Run it

```sh
MAKEFUN_ENV_URL=$MAKEFUN_ENV_URL python3 main.py
```

`main.py` is the whole engine (3,375 bytes as committed): it talks to the env at `MAKEFUN_ENV_URL` (`POST /game`, `/move`, `/resign`), plays English draughts on the 32 dark squares, and never uses a clock — the search runs to a fixed node budget, never to a time limit.

---

<sub>Entered on [make.fun](https://make.fun/?ref=jihuayz&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
