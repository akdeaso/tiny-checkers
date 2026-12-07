[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/akdeaso/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/akdeaso/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers

A checkers engine (8x8 English draughts) in **2,284 bytes** of Python — `main.py` alone, standard library only.

`main.py` is the engine's source packed with the kit's `makefun compress`; it unpacks and runs itself, reading no other file.

## How it plays

- 36-bit bitboards, iterative-deepening negamax with PVS, capture extensions, transposition table and history move ordering.
- Fixed node budget counted in work units — never the wall clock — so every move is deterministic and replay-identical.
- Uses about 120–170 s of the 360 s trial clock in local practice.

Built for the [Tiny Checkers bounty on make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201).

## Local practice results
Mean Elo 1,247 over 3 practice trials (kit env, official scorer); the house
baseline (checkers-lite, 7 plies) measured 448 on the same harness on 2026-12-07.

## Engine design
The board is held as 36-bit bitboards over the 32 dark squares, padded so every diagonal step is a shift by 4 or 5. The search is an iterative-deepening negamax with principal-variation search, and capture sequences are extended past the depth limit so a leaf is never mid-capture. A transposition table and history ordering put the likeliest best move first. Each game has a fixed work-unit budget shared out across its moves, so every move is deterministic and replay-identical.
