[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/akdeaso/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/akdeaso/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers

A checkers engine (8x8 English draughts) in **3,654 bytes** of Python — `main.py` alone, standard library only.

`main.py` is the engine's source packed with the kit's `makefun compress`; it unpacks and runs itself, reading no other file.

## How it plays

- 36-bit bitboards, iterative-deepening negamax with PVS, capture extensions, transposition table and history move ordering.
- Small NNUE-style evaluation: 128 piece-square inputs to 16 clipped-ReLU hidden units plus a linear term, trained on 174k self-play positions (house-engine games) and quantized to one printable character per weight.
- Fixed node budget counted in work units — never the wall clock — so every move is deterministic and replay-identical.
- Uses about 235–325 s of the 360 s trial clock in local practice (shared box).

Built for the [Tiny Checkers bounty on make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201).

## Local practice results
Mean Elo **1,344** over 3 practice trials (kit env, official scorer), plus 1,341 on a
fresh trial 4: trial-0 1,383 (4W/17D/3L), trial-1 1,353 (5W/15D/4L),
trial-2 1,297 (3W/18D/3L), trial-4 1,341 (3W/18D/3L). The v1 engine measured
1,247 on the same trials; the house baseline (checkers-lite, 7 plies) measured
448 on the same harness on 2026-12-07. Live board (2026-12-07 16:27 WIB):
rank-10 threshold Elo 1,640, v1's live practice Elo 1,150 — v2 is queued for
submission on 2026-12-08 07:05 WIB (daily UTC submission cap).

## Engine design
The board is held as 36-bit bitboards over the 32 dark squares, padded so every diagonal step is a shift by 4 or 5. The search is an iterative-deepening negamax with principal-variation search, and capture sequences are extended past the depth limit so a leaf is never mid-capture. A transposition table and history ordering put the likeliest best move first. Each game has a fixed work-unit budget shared out across its moves, so every move is deterministic and replay-identical.
