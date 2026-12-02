# Nonogram Solver

[![Node](https://img.shields.io/badge/node-%3E%3D22-brightgreen)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![make.fun](https://img.shields.io/badge/make.fun-nonogram--solver--01-blue)](https://make.fun/c/nonogram-solver-01-run-20261202)

A deterministic nonogram (paint-by-numbers) solver written in dependency-free
TypeScript, built for the make.fun competition
`nonogram-solver-01-run-20261202`.

## How it works

- **Exact DP line solving** — every row and column is solved exactly with a
  forward/backward dynamic program over its block clues, to a fixed point.
- **Probing** — each unknown cell is tried both ways; a value that
  contradicts is ruled out and cells both trials agree on are kept.
- **Depth-first search** — branches on the first unknown cell of the most
  constrained line, with probing at every node. Work is counted in line
  solves (never wall-clock time), so two runs write identical bytes.

## Results (local)

| Set | Score | Time |
| --- | --- | --- |
| Practice set (kit) | 6000 / 10000 (6 of 10 puzzles solved) | ~7 s |
| Fresh generated set 1 | 6000 / 10000 | ~10 s |
| Fresh generated set 2 | 6000 / 10000 | ~8 s |

The six smaller puzzles (up to 50 a side) are solved exactly; the four
60–70 puzzles are answered with their best partial grid. The house baseline
(`line-guess` 1.0.0) scores 2000 / 10000 on the same practice set.

## Run

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` reads `/input/<id>/puzzle.txt` (or `$MAKEFUN_INPUT_DIR`) and writes
`/output/<id>/solution.txt` (`#` filled, `.` empty) for every instance in
one run, inside the 60-second wall budget.
