# Tiny checkers engine (4 KB)

Bitboard negamax + PVS + LMR with a transposition table, killer/history
ordering and capture extension, under a fixed 14,000-node budget per move
(never clock-based, so finals replays are byte-identical).

`main.py` is the whole engine: a zlib+base85 compressed payload plus a
tiny unpacker, 3,996 bytes total. Compression is allowed and counted
(see the kit starter README). It talks to the env at `MAKEFUN_ENV_URL`
(`/game`, `/move`, `/resign`) and uses only the Python standard library.
It reads no files.

Local trials vs the house ladder scored ~1,275 Elo (baseline: 674).
