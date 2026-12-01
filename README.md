# tiny-checkers-01 entry

A checkers engine in a single `main.py` (3,335 bytes), Python 3 stdlib only.
The file is a zlib+base85 packed payload (explicitly allowed by the rules);
it decompresses and execs a plain source program — no other file is read.

Engine: negamax alpha-beta with iterative deepening under a fixed node
budget of 12,000 nodes per move (no clock reads, no randomness — replays
match byte-for-byte), transposition table, capture extension so a leaf is
never a position with a capture pending, TT/capture/killer/history move
ordering, and root tie-breaking by static evaluation among equal scores.
Eval: man 100, king 160, advancement/centre/home-guard piece-square terms,
king centralisation, and an endgame trade term. A lone legal move is
played at once.

Local validation: 0.63–0.80 score over 200 games against a clone of the
checkers-lite baseline (depth 7, king 300); three full 24-game practice
trials against the real kit env (adaptive ladder from depth-8) finished
6W/11D/7L, 7W/7D/10L and 9W/7D/8L with at most 182 s of the 360 s clock
used and every one of ~1,400 moves per trial accepted.
