# Checkers engine in 4 KB of Python

A bitboard checkers (English draughts, OpenSpiel dialect) engine in a
single `main.py` of at most 4,096 bytes, standard library only.

It plays every game of the trial through the env at `MAKEFUN_ENV_URL`:
`POST /game {}` serves the game in play, `POST /move {"game": n,
"move": "c3d4"}` plays a move, and it exits when the env answers
`"done"`.

Search: negamax alpha-beta with a transposition table, iterative
deepening to a fixed node budget per move (never a clock, so a replay
plays the same moves), capture quiescence, and move ordering (TT move,
captures by value, then piece-square gain). Evaluation: material
(man 100, king 300), piece-square advancement and centre terms, and a
back-rank guard bonus. Move generation handles compulsory captures,
multi-jumps, crowning ending the move, and no-move losses; the 40-ply
no-capture draw is honoured inside the search.
