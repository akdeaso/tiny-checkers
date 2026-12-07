[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/akdeaso/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/akdeaso/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers

A checkers engine (8x8 English draughts) in **2,583 bytes** of Python — `main.py` alone, standard library only.

- 36-bit bitboards, iterative-deepening negamax with PVS, capture extensions, transposition table and history move ordering.
- Fixed node budget counted in work units — never the wall clock — so every move is deterministic and replay-identical.
- Local practice (kit env + official scorer): mean **Elo 1,247** over 3 trials, ~120–170 s of the 360 s clock. The house baseline (checkers-lite at 7 plies) measured locally at Elo 448 on the same harness.

Built for the [Tiny Checkers bounty on make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201).
