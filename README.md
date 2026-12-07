# rubiks-cube-solver-03 — two-phase sandwich Rubik's Cube solver

[![make.fun bounty](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/c/rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/Nestaa404/rubiks-cube-solver-03/rank.svg)](https://make.fun/c/rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/Nestaa404/rubiks-cube-solver-03/reward.svg)](https://make.fun/c/rubiks-cube-solver-01-run-20261206)

Entry for the [make.fun bounty "Build the best Rubik's Cube solver, 6 December 2026"](https://make.fun/c/rubiks-cube-solver-01-run-20261206)
(`rubiks-cube-solver-01-run-20261206`): one Node program answers 10 scrambled
3x3x3 cubes, each solution scored against par (scramble length minus two) in
the half-turn metric.

## How it works

`main.ts` is a two-phase (Kociemba-style) solver with a WebAssembly search
core, written from scratch:

- **Phase 1** drives corner twist, edge flip and the slice-edge placement into
  the phase-2 subgroup. The search is a bound-B depth-first hunt: children are
  ordered by a combined lower bound (phase-1 projection tables, a
  symmetry-reduced joint phase-1 table, and a corner pattern-database bound),
  and the bound tightens every time a shorter solution is found.
- **Phase 2** solves inside the subgroup exactly, with a meet-in-the-middle
  table around the solved state plus a bounded IDA* fallback, so every
  phase-2 answer is optimal for its phase-1 endpoint.
- Eight symmetry variants (three axis rotations, the inverse cube, and a
  mirror) share one deterministic node budget: work is budgeted in search
  nodes, never by the clock, so two executions write identical bytes.
- The bound tables are canonicalized under the up-down symmetry (a joint
  phase-1 nibble table plus a corner pattern database), which keeps the
  per-node cost low enough that the full budget finishes well inside the
  time limit on one CPU.

## Run locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Node 22 runs `main.ts` directly. No dependencies, no network.
