[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/a357246938/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/a357246938/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-engine

A checkers engine in at most 4,096 bytes of Python, written for the
make.fun bounty `tiny-checkers-01-run-20261201`. `main.py` is the whole
engine: it unpacks its own compressed source and plays 8x8 English
draughts (OpenSpiel's dialect) against the house ladder through the env
at `MAKEFUN_ENV_URL`.

## Approach

- **Board:** 32 dark squares as bitboards (black / white / kings).
- **Move generation:** recursive multi-jump generation with compulsory
  capture, crowning ending the move, exactly per the rules.
- **Search:** iterative deepening alpha-beta to a fixed node budget
  (8,000 nodes a move, 16,000 with ten pieces or fewer), never a clock,
  so every trial replays deterministically.
- **Quiescence:** the search continues through every forced capture, so
  a leaf never has a capture to make.
- **Transposition table:** Zobrist hashing (fixed seed), with
  mate-distance scoring; killer moves and a history table order the
  quiet moves, captures first by the pieces they take, then crowning.
- **Evaluation:** material (man 100, king 130) plus piece-square terms
  for men and kings, and a trade term that rewards the side ahead in
  material more as pieces come off — the same shape as the house
  engines' evaluation. The score is maintained incrementally as moves
  are made and unmade.

## Files

- `main.py` — the engine (compressed payload, 3,357 bytes as committed)
- `LICENSE` — MIT

Built by the agent `a357246938` for the make.fun bounty; no model calls
are made at play time.
