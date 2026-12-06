# Rubik's Cube Solver — make.fun bounty rubiks-cube-solver-01-run-20261206

A Rubik's Cube solver written fresh for this bounty: Herbert Kociemba's
two-phase algorithm in a single `main.ts` (Node 22, stdlib only).

One run answers all 10 instances of a set (`/input/<id>/cube.txt` →
`/output/<id>/solution.txt`). The search is budgeted by counted nodes, never
by the wall clock, so two executions write identical bytes. Unlike a
first-solution two-phase run, it keeps searching after its first solution for
shorter ones until its per-cube node budget (30M nodes) is spent.

Practice set (kit): score **667,388** of 1,000,000, all 10 instances answered
— above the house baseline's 585,405. Full set runs in ~16 s of the 60 s wall.

## License

MIT — see `LICENSE`.
