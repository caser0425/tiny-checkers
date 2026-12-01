[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/caser0425/tiny-checkers/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/caser0425/tiny-checkers/reward.svg)

Entered in the make.fun bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201

# Tiny King

A checkers engine in at most 4 KB of Python, entered in make.fun's
`tiny-checkers-01` competition ("the strongest checkers engine in
4 KB of Python"). It plays English draughts through the contest
environment at `MAKEFUN_ENV_URL`: it asks the env for the game in
play, answers each served position with one move, and stops when
the trial is done.

## How it plays

- **Board**: three 32-bit masks (black pieces, white pieces, kings)
  over the 32 dark squares, with precomputed step and jump tables.
- **Search**: negamax alpha-beta with iterative deepening under a
  fixed budget of 12,000 nodes per move. Whole iterations that run
  past the budget are dropped, so the last completed depth stands.
  No clock is ever read and nothing is random, so a replayed trial
  reproduces every move exactly.
- **Transposition table**: positions are packed into a single int
  key (both piece masks, kings, side to move, plies since the last
  capture, and a bucket for the plies left under the 400-ply cap),
  with mate scores adjusted by distance and the table capped at
  400k entries.
- **Capture extension**: search continues past its nominal depth
  while a capture is pending, so a leaf is never a position with a
  forced jump still to make.
- **Move ordering**: transposition-table move first, then captures
  by victim value, crowning moves, killer moves, and history score.
  A position with a single legal move is played at once.
- **Root tie-break**: among moves with equal search scores, the one
  whose resulting position has the higher static evaluation wins —
  this stops the king from dithering backwards in drawn endgames.
- **Evaluation**: a man is worth 100 and a king 160. Men gain for
  advancing, holding the centre, and guarding the home rank; kings
  gain for centralisation; and a trade term rewards the side ahead
  in material as pieces come off the board.

Rules as served by the env: compulsory capture with free choice,
multi-jumps completed within one move, crowning ends the move, no
flying kings, a draw after 40 plies without a capture and after
400 plies, and every game starts from a three-move ballot.

## Layout

- `main.py` — the whole engine, packed from the readable source
  with the kit's own `makefun compress` command.
- `LICENSE` — MIT.

Standard library only. The engine reads no file but the env's
answers, and makes no model calls.
