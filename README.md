# PAYNT models

Models and benchmark sets for [PAYNT](https://github.com/randriu/synthesis).

This is a first collection: the models of PAYNT's AR search experiments, taken from PAYNT's `models/` folder and from molehill's benchmark
set (see Sources). PAYNT still keeps its own copies.

## Layout

```
models/<type>/<model>/    one folder per model
suites/<suite>/           benchmark sets: which models, with which properties and options
```

### Model types

| folder | what PAYNT gets |
|---|---|
| `dtmc-sketches` | a PRISM `dtmc` template with holes: a family of Markov chains |
| `mdp-sketches` | a PRISM `mdp` template with holes: a family of MDPs (policy trees, robust policies) |
| `pomdps` | a POMDP, as PRISM or DRN (FSC synthesis with `--fsc-memory-size`, decision trees for POMDPs) |
| `mdps` | an MDP without holes, as PRISM or as DRN with state valuations (decision-tree synthesis) |

The type says what kind of input a model is, not which problem it is used for: the same POMDP serves FSC and decision-tree synthesis. A
problem (decision trees, robust synthesis, general colorings, ...) is a suite. A new type folder is needed only for a new kind of input, for
example games or Dec-POMDPs.

### A model folder

- the model: `sketch.templ` (PRISM, PAYNT's default name) or a `.drn` file, and the files it needs (`state-valuations.json`, ...)
- property files, `*.props` (`sketch.props` is PAYNT's default)
- `index.json`: where the model comes from. For each source folder (repository, commit, path) it lists which of its files became which
  file here.

A model that was in several places (the same sketch in several paper folders, PAYNT's performance tests and molehill's set) is here once. A
property file that differed between them is named after its source: `q1-sat-m2.props` (molehill's `sat_mem_2_...`), `uai22-mo.props`.

A model is named after the folder of its oldest source. When two different models had the same name, the newer one has its origin appended:
`grid-jair24`, `pole-jair24`, `dpm-q1`.

### Suites

`suites/<suite>/benchmarks.toml` lists the benchmarks of a suite, one `[[benchmark]]` each:

| key | |
|---|---|
| `name` | the benchmark's name |
| `model` | a folder of `models/` |
| `args` | passed to `paynt` after the model folder |
| `expected` | the result PAYNT must report, where it is known (`feasible: yes`, `feasible: no`, `optimum: ...`) |
| `note` | optional |

To run one: `paynt models/<model> <args...>`. `lists/` holds subsets of the suite, one benchmark name per line.

| suite | |
|---|---|
| `ar-search-2026-12` | the 361 benchmarks of the AR search experiments (PAYNT PR #180) |

## Sources

- PAYNT ([randriu/synthesis](https://github.com/randriu/synthesis)) at `7eecb8d7`: `models/archive` (`cav21-paynt`, `jair24-synthesis`,
  `cav23-saynt`, `uai22-pomdp`, `voihp`), `models/dtmc`, `models/mdp`, `models/performance-test`, and `models/paynt-hard-examples`, which
  is not in PAYNT's repository (ToVer's product POMDPs, see their `README.md`)
- molehill ([linusheck/molehill](https://github.com/linusheck/molehill)) at `b5f574aa`: `resources/benchmark-q1`, the benchmarks of the
  SMPMC paper
