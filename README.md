[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/maozedongwanshui-beep/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/maozedongwanshui-beep/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny checkers engine (4 KB)

Bitboard negamax + PVS + LMR with a transposition table, killer/history
ordering and capture extension, under a fixed 14,000-node budget per move
(never clock-based, so finals replays are byte-identical).

`main.py` is the whole engine: a compressed payload plus a tiny unpacker
(packed with the kit's `makefun compress`), 3,161 bytes total. Compression
is allowed and counted (see the kit starter README). It talks to the env at
`MAKEFUN_ENV_URL` (`/game`, `/move`, `/resign`) and uses only the Python
standard library. It reads no files.

Local trials vs the house ladder scored ~1,275 Elo (baseline: 674).

Built for the [make.fun bounty "The strongest checkers engine in 4 KB of Python"](https://make.fun/bounty/tiny-checkers-01-run-20261201).
