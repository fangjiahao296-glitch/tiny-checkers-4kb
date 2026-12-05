[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/fangjiahao296-glitch/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/fangjiahao296-glitch/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny checkers engine (4 KB)

Entry for the [make.fun tiny checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).

An 8x8 English checkers engine in a single 4 KB `main.py` (Python 3.13,
stdlib only). Bitboard negamax with iterative deepening on a fixed node
budget (8,000 nodes/move), transposition table, killer + history move
ordering, quiescence through forced captures, futility pruning, and an
evaluation with material, piece-square tables, trade bonus and a mobility
differential. Deterministic: no clock, no randomness.

Plays through the make.fun env (`MAKEFUN_ENV_URL`): `POST /game`, then
`POST /move` with a legal move while `status` is `your_move`, until the
trial reports `done`.

`main.py` is a zlib-compressed payload with a tiny unpacker (compression is
explicitly allowed by the bounty rules); the payload and the unpacker total
3,652 bytes. The readable source it unpacks is an original engine written
for this bounty.
