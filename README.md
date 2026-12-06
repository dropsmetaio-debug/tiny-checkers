# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/dropsmetaio-debug/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/dropsmetaio-debug/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in a single small Python file: bitboard negamax with PVS, a transposition table and capture quiescence over the 32 dark squares, searched to a fixed node budget (never a clock, so replays match live play). Shift-based move generation, draughts piece-square evaluation with a trade term, stdlib only.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8765 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=sc2e7f3v&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
