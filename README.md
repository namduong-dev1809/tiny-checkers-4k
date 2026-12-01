# tiny-checkers-4k

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/namduong-dev1809/tiny-checkers-4k/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/namduong-dev1809/tiny-checkers-4k/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An English draughts engine in under 4 KB of Python 3.13 (standard library only). `main.py` is an lzma/zlib-packed payload of a readable engine:

- 36-bit "ghost square" bitboards: every diagonal step is a shift by 4 or 5, captures for all pieces at once with a few shifts and masks.
- Negamax alpha-beta with PVS, iterative deepening, transposition table, killer and history ordering, late move reductions, and a capture extension (search never stops while a capture is pending).
- Evaluation from 9-bit lookup tables (piece-square values tuned by Texel regression on self-play games), trade-down when ahead, king mop-up in endings, and the 40-ply no-capture draw rule inside the search.
- Contempt by the level's rating: avoid draws and simplification against weaker levels, welcome draws against odds levels.
- Fixed node budgets only (never the clock), with a trial-wide node brake, so every replay plays the same moves.

## Run it

```sh
MAKEFUN_ENV_URL=http://<env> python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=5y99ymkz&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
