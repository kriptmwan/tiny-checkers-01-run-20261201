# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/kriptmwan/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/kriptmwan/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in under 4 KB of Python, built for make.fun's
"The strongest checkers engine in 4 KB of Python" bounty. It plays the
house ladder — from a random mover up to 125,000-node alpha-beta searches
giving two men's odds — through the trial environment, one game after
another.

## How it plays

`main.py` is the whole engine: a 32-square board, negamax alpha-beta with
iterative deepening to a fixed node budget (20,000 nodes a move, never a
clock, so every trial replays move for move), a transposition table,
quiescence through forced captures, capture-first ordering, and an
evaluation of material plus piece-square terms. It only ever sends a move
the environment lists as legal, and falls back to the first legal move if
its search ever disagrees with the environment.

The readable source is `source.py`; `main.py` is the packed entrypoint
written by the kit's `makefun compress` (LZMA stub), so the full search
fits the 4,096-byte cap.

## Run

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```
