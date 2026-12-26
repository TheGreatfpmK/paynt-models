# AR search experiments (PAYNT PR #180, December 2026)

The benchmarks on which AR's new search (harmonization, best-first search, binary and learned splits; PAYNT issues #133 and #134) was
compared with PAYNT's master. Each run was `paynt <model> <args> --timeout 300` with `--method ar` (or `hybrid`) and a 4 GB memory limit.

The experiments took every (folder, property file) pair of the following, 453 benchmarks, and kept the 361 that PAYNT can load:

- PAYNT's `models/archive` (except `atva24-policy-trees`, `dynasty` and `shepherding`), `models/dtmc`, `models/mdp`,
  `models/performance-test` and `models/paynt-hard-examples`. POMDPs ran with memory 1 and 2, the ToVer products of
  `paynt-hard-examples` with memory 1 only.
- molehill's 106 Q1 benchmarks, with the memory in their name.

The 92 left out use old formats, properties that need constants, CTMCs, ... They include molehill's `jair/sat_refuel-06-res` and
`jair/unsat_refuel-06-res`, which declare `pick : [0..4]` but assign 5 to 7, so Storm rejects them.

Names are the ones the experiments used: the folder in PAYNT's `models/` (or `q1/` for molehill's set), then `:<file>` when the property
file is not `sketch.props`, then `@m<N>` for `--fsc-memory-size N`.

`expected` holds molehill's sat/unsat labels of the Q1 benchmarks, except for two:

- `q1/pomdps/unsat_mem_1_hallway` is feasible: a design reaches 0.21876403332039523 ≥ 0.2 in exact arithmetic.
- `q1/pomdps/unsat_mem_1_drone-8-2` has no `expected`: PAYNT finds a design with 0.959871 ≥ 0.95 (six Storm solvers agree), but the exact
  check did not finish.

## Lists

| list | benchmarks | |
|---|---:|---|
| `feasibility` | 130 | no objective |
| `objective` | 231 | an objective (with or without constraints) |
| `objective-with-constraints` | 22 | an objective and at least one constraint |
| `unfinished` | 104 | some configuration of AR did not finish within 300 s; these ran again for 1 h |
| `unfinished-feasibility`, `unfinished-objective` | 18, 86 | `unfinished`, split by `feasibility` and `objective` |
| `hybrid-objective` | 171 | the objective benchmarks Hybrid accepts (CEGIS refuses the others) |
| `hybrid-unfinished` | 78 | Hybrid did not finish within 300 s |
| `max-open` | 11 | long runs (1 h) for the study of the open-node cap |
