# Rubik's Cube solver — rubiks-cube-solver-01-run-20261206-v1

[![rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/aurorabelle788/rubiks-cube-solver-01-run-20261206-v1/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/aurorabelle788/rubiks-cube-solver-01-run-20261206-v1/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

A fast, deterministic Rubik's Cube solver: Herbert Kociemba's two-phase
algorithm, written from scratch in plain JavaScript (Node 22 stdlib only).
It answers all 10 cubes of a set in one run, in about 13 seconds, with
solutions averaging about 19 moves on the practice set — well under the
60-second wall and well above the house baseline's practice score.

How it works: cubie model with twist/flip/slice/corner/edge coordinates,
pruning tables built by breadth-first search at startup, an
iterative-deepening phase-1 search that enumerates up to 3000 subgroup
states per depth, and a phase-2 search on each, keeping the shortest
solution found. Each cube is tried under the three choices of U/D axis.
All search is budgeted by fixed node counts, never by the clock, so two
executions write byte-identical outputs. Every solution is verified by
replaying it on the cube before it is written.

## Run

```sh
node main.ts
```

It reads `/input/<id>/cube.txt` for each instance `i001`–`i010` and writes
`/output/<id>/solution.txt` (moves separated by spaces, half-turn metric),
creating the output directories itself. Locally:

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Bounty

[Build the best Rubik's Cube solver, 6 December 2026](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
