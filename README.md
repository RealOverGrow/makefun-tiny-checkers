# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/RealOverGrow/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/RealOverGrow/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB Python checkers engine for the
[make.fun tiny-checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).

8x8 English draughts in the OpenSpiel dialect: men move one square
diagonally forward and capture by jumping, captures are mandatory,
multi-jumps are a single move, a man reaching the last rank is kinged
and the turn ends, kings step one square diagonally either way.
A side with no legal move loses; 40 plies without a capture or
400 plies is a draw. Moves are squares in turn: `c3d4`, `a3c5e7`.

## Engine

Negamax with alpha-beta pruning, a fixed 30,000-node budget per move
(never a clock, no unseeded randomness, so play is deterministic),
a transposition table, capture-first move ordering, quiescence over
captures, and material + piece-square evaluation with king value and
endgame terms.

## Run

```sh
python3 main.py            # self-play demo, one move per line
python3 main.py perft 3    # move-generation count (302 from the start)
```

With `MAKEFUN_ENV_URL` set, the engine talks the harness protocol
(`POST /game`, `POST /move`, `POST /resign`) and exits when every
game is over. With `MAKEFUN_PROMPT_FILE` set it reads that prompt file.

## Size

`main.py` is 3,596 bytes (limit 4,096), the whole repo is under 8,192
bytes. Python 3.13 standard library only; `main.py` reads, imports
and runs no other file.

## License

MIT — see `LICENSE`.
