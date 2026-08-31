## Overview

`nwkit asr` infers categorical ancestral states and imputes missing tip states under a continuous-time Mk model.

The command reads a rooted Newick tree with branch lengths and a TSV trait table with a `leaf_name` column. It reports posterior state probabilities or the maximum a posteriori state. By default, all nodes are reported, including observed tips, missing tips, and internal nodes.

Supported rate models:

| Model | Meaning |
| --- | --- |
| `ER` | Equal rates. All off-diagonal transition rates share one parameter. |
| `SYM` | Symmetric pairwise rates. The rate from A to B equals the rate from B to A. |
| `ARD` | All rates different. Each directed transition has its own rate. |

`SYM` and `ARD` use maximum-likelihood rate fitting with SciPy. `ER` can either use `--rate` as a fixed off-diagonal rate or estimate the rate when `--rate` is omitted.

## Basic ancestral-state reconstruction

### Command

```bash
nwkit asr \
  --infile tree.nwk \
  --trait traits.tsv \
  --state-column habitat \
  --states x,y \
  --rate 0.1 \
  --output probabilities \
  --outfile asr.tsv
```

### tree.nwk

```text
((A:1,B:1):1,(C:1,D:1):1);
```

### traits.tsv

| leaf_name | habitat |
| --- | --- |
| A | x |
| B | x |
| C | y |
| D |  |

Empty trait values, `NA`, `NaN`, `nan`, `?`, `missing`, and `unknown` are treated as missing by default. Leaves absent from the trait table are also treated as missing.

![A trait table with observed states x and y and a missing value for tip D is analyzed under an ER Mk model; internal nodes and D are displayed as posterior-probability pies, with D marked as imputed.](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/asr-posterior-imputation.svg)

*Figure 1. Posterior ancestral-state reconstruction and missing-tip imputation for the basic ER example. Observed tips have single-color states, whereas internal nodes and D show posterior probabilities as proportional sectors. The dashed ring marks D as imputed because its observed state was missing. Its MAP state is y, but the retained posterior probabilities—`P(x)=0.357` and `P(y)=0.643`—make the uncertainty explicit.*

By default, `nwkit asr` writes all nodes. Observed tips are included with their input state in `observed_state`; missing tips have `is_imputed` set to `True`.

### asr.tsv

| branch_id | parent | node_class | name | observed_state | is_imputed | map_state | map_probability | p_x | p_y |
| ---: | ---: | --- | --- | --- | --- | --- | ---: | ---: | ---: |
| 0 | -1 | root |  |  | False | x | 0.6431916099 | 0.6431916099 | 0.3568083901 |
| 1 | 0 | intnode |  |  | False | x | 0.9670246292 | 0.9670246292 | 0.0329753708 |
| 2 | 0 | intnode |  |  | False | y | 0.6748946273 | 0.3251053727 | 0.6748946273 |
| 3 | 1 | leaf | A | x | False | x | 1.0000000000 | 1.0000000000 | 0.0000000000 |
| 4 | 1 | leaf | B | x | False | x | 1.0000000000 | 1.0000000000 | 0.0000000000 |
| 5 | 2 | leaf | C | y | False | y | 1.0000000000 | 0.0000000000 | 1.0000000000 |
| 6 | 2 | leaf | D |  | True | y | 0.6431916099 | 0.3568083901 | 0.6431916099 |

## MAP-only output

Use `--output map` to report only the most likely state and its posterior probability.

```bash
nwkit asr \
  -i tree.nwk \
  --trait traits.tsv \
  --state-column habitat \
  --states x,y \
  --rate 0.1 \
  --output map \
  -o asr_map.tsv
```

The output columns are:

| Column | Meaning |
| --- | --- |
| `branch_id` | Node/branch identifier matching `nwkit nwk2table` traversal order. |
| `parent` | Parent branch ID, or `-1` for the root. |
| `node_class` | `root`, `intnode`, or `leaf`. |
| `name` | Node name when available. |
| `observed_state` | Observed tip state; blank for internal nodes and missing tips. |
| `is_imputed` | `True` for missing tips. |
| `state` | Maximum a posteriori state. |
| `probability` | Posterior probability of the MAP state. |

## Reporting fitted model metadata

Use `--model-out` to save fitted model parameters and likelihood.

```bash
nwkit asr \
  -i tree.nwk \
  --trait traits.tsv \
  --state-column habitat \
  --states x,y \
  --model SYM \
  --model-out asr_model.tsv \
  -o asr.tsv
```

Example `asr_model.tsv`:

| model | num_states | states | root_prior | root_prior_values | rate_estimated | log_likelihood | rate_bounds | rate_x_to_y | rate_y_to_x |
| --- | ---: | --- | --- | --- | --- | ---: | --- | ---: | ---: |
| SYM | 2 | x,y | equal | 0.5,0.5 | True | -1.9616585060 | 1e-09,1000.0 | 0.3465738111 | 0.3465738111 |

This table uses the same `tree.nwk` and `traits.tsv` as the basic example,
with the default equal root prior. Values are rounded to ten decimal places;
fitted rates can vary slightly across numerical environments. For these two
states, the theoretical optimum is `rate = log(2)/2` (about `0.34657359`),
with `log_likelihood = log(9/64)` (about `-1.96165851`).

## Stochastic mapping summary

Use `--stochastic-map-out` to sample stochastic maps and summarize transition counts per branch.

```bash
nwkit asr \
  -i tree.nwk \
  --trait traits.tsv \
  --state-column habitat \
  --states x,y \
  --model ER \
  --rate 0.5 \
  --stochastic-map-out stochastic_map.tsv \
  --n-sim 100 \
  --seed 1 \
  -o asr.tsv
```

The stochastic map output contains one row per branch and directed state transition:

| Column | Meaning |
| --- | --- |
| `branch_id` | Branch where transitions were sampled. |
| `from_state`, `to_state` | Directed state transition. |
| `total_count` | Total sampled transition count across all simulations. |
| `mean_count` | Mean transition count per simulation. |
| `posterior_frequency` | Fraction of simulations with at least one such transition on the branch. |
| `num_simulations` | Number of stochastic maps sampled. |

## Annotated tree output

Use `--tree-out` to write an NHX-annotated Newick tree.

```bash
nwkit asr \
  -i tree.nwk \
  --trait traits.tsv \
  --state-column habitat \
  --states x,y \
  --tree-out asr_annotated.nwk \
  --tree-annotation all \
  -o asr.tsv
```

`--tree-annotation` controls the NHX properties:

| Value | Properties |
| --- | --- |
| `state` | `asr_state` |
| `probability` | `asr_probability` |
| `map` | `asr_state`, `asr_probability` |
| `all` | MAP properties plus `asr_observed_state` and per-state posterior probabilities such as `asr_p_x` |

## Ambiguous or polymorphic states

By default, `|` separates ambiguous states. A value such as `x|y` is treated as "x or y" in the tip likelihood.

```bash
nwkit asr \
  -i tree.nwk \
  --trait traits.tsv \
  --state-column habitat \
  --states x,y,z \
  --ambiguous-separator '|' \
  -o asr.tsv
```

## Options

- `--trait PATH`: TSV file with `leaf_name` and a categorical state column.
- `--state-column STR`: trait column to analyze.
- `--states STATE1,STATE2,...`: optional state order. Observed states not listed here are rejected.
- `--missing-values STR`: comma-separated values treated as missing.
- `--model ER|SYM|ARD`: Mk rate model.
- `--rate FLOAT`: fixed ER rate, or initial rate for SYM/ARD optimization.
- `--rate-bounds MIN,MAX`: positive optimization bounds for Mk rates.
- `--root-prior equal|empirical`: prior state frequencies at the root.
- `--target all|intnode,missing-leaf|leaf`: comma-separated node classes to report. The default is `all`; use `intnode,missing-leaf` to omit observed leaves. Legacy values `tip` and `missing_tip` remain accepted.
- `--output probabilities|map`: posterior-probability table or MAP-only table.
- `--model-out PATH`: optional fitted model metadata TSV.
- `--tree-out PATH`: optional NHX-annotated Newick output.
- `--tree-annotation state|probability|map|all`: properties written to `--tree-out`.
- `--stochastic-map-out PATH`: optional stochastic-map summary TSV.
- `--n-sim INT`: number of stochastic-map simulations.
- `--seed INT`: random seed for stochastic mapping.

The `leaf_name` input key and output identifiers follow the shared [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions).
