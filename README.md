# Tiny checkers engine (4 KB)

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
