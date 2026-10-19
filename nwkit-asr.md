## Overview

`nwkit asr` infers categorical ancestral states and imputes missing tip states under a continuous-time Mk model.

The command reads a rooted Newick tree with branch lengths and a TSV trait table with a `leaf_name` column. It reports posterior state probabilities or the maximum a posteriori state. By default, all nodes are reported, including observed tips, missing tips, and internal nodes.

Tree and trait-table files use UTF-8 (an optional BOM is accepted), including on Windows.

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

## Find branch IDs before assigning regimes

Use `nwkit nwk2table` on the **same input tree** you will pass to ASR:

```sh
nwkit nwk2table -i tree.nwk --input-rooted yes -o branches.tsv
```

The table includes `branch_id`, `parent`, `name`, and `dist`. Root 0 has parent
`-1`; every other ID identifies the branch entering that node from its parent.
IDs follow level-order traversal of the input tree, including unnamed internal
nodes. No preliminary ASR fit is needed.

The computed `branch_id` drawing property described below is available from GitHub version 0.43.8. `nwk2table` is also available.

To see those same IDs on a tree, use the computed `branch_id` label property:

```sh
nwkit draw -i tree.nwk --input-rooted yes -o branch-ids.svg \
  --node-label-property branch_id --node-label-target all \
  --node-label-prefix 'ID=' --support-labels no \
  --species-overlap-node-plot no --figure-width 6 --figure-height 2.5
```

PDF and PNG destinations work as well. IDs are displayed as integers. The `all`
target includes root and tips; the default label target is only internal nodes.
Drawing computes IDs before `--ladderize` and `--max-visible-tips`, so these
display operations preserve the original mapping. A collapsed clade shows its
original clade-root ID, not the IDs of hidden descendants; use the uncollapsed
tree to prepare a complete regime map. Selecting `branch_id` recomputes IDs from
the input tree even if NHX already contains a property with that name.

For example, `((A:1,B:1):1,C:2);` has root 0, the A/B internal node 1, C 2,
A 3, and B 4. Assigning the entire A/B clade to `high` gives:

```tsv
branch_id	regime
0	baseline
1	high
2	baseline
3	high
4	high
```

Save **only these two columns** as `regimes.tsv` and pass
`--regime-map regimes.tsv` with a regime model such as OUM or MK-REGIME. Every
ID, including root 0, must occur exactly once. Assignments are per incoming
branch and do not automatically propagate to descendants. The map specifies
the regimes; ASR does not search for their locations.

Rerooting, pruning, or reordering the actual input tree can change IDs. If the
input changes, regenerate both the ID table/figure and the regime map. Use the
same input format and rootedness interpretation in all commands.

![Input-tree branch IDs matching nwk2table and ASR](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/asr-branch-ids.svg)

The figure uses the five-node example above. Labels identify nodes and their incoming branches; ID 0 identifies the root.

For continuous and discrete regime-model options, see the [ancestral reconstruction guide](https://github.com/kfuku52/nwkit/blob/master/docs/guides/ASR.md).

## Continuous ASR figures and simulated histories

These figure options are available from GitHub version 0.43.8. Add `--figure-out asr.pdf` to a continuous
ASR command to show the tree beside node means, conditional marginal intervals,
and observed tips. PNG and SVG are also supported.

Add `--figure-simulations 1 --seed 7` for a further panel with a simulated history:

```sh
nwkit asr -i tree.nwk --input-rooted yes \
  --trait traits.tsv --state-column "Trait value" --figure-tip-heatmap yes --figure-trait-tip-labels yes --model OU \
  -o asr.tsv --figure-out asr.pdf --figure-simulations 1 --seed 7
```

The ASR and simulation panels use the same branch colors, depth axis, and trait
scale. Each history is joint across the tree: daughter branches inherit the
same simulated parent value. OU optima are dashed references, not ancestral
values. In the ASR panel, straight segments only connect node means; in the
simulation panel, paths connect exact Gaussian draws at a finite grid of points.
The input tree and the ASR fit are unchanged.

- `--figure-simulation-mode unconditional` is the default. It generates new
  latent histories using fitted/fixed parameters, without conditioning on the
  observed tips. Proper OU roots follow the selected prior. With an improper
  flat root, histories start at the inferred root mean; the figure states this.
- `--figure-simulation-mode conditional` draws joint posterior histories.
  Error-free observed tips are pinned to their values; noisy and missing tips
  remain uncertain. Both modes condition on the selected parameters and tree.
- `--figure-simulations N` overlays N histories. `--figure-simulation-steps 200`
  is the default resolution along the longest branch; shorter branches receive
  proportional counts. The finite grid does not show every intervening fluctuation.
- Multivariate histories are checked before tree subdivision against a 512 MiB
  estimate for matrices and sample arrays. Conditional histories retain more
  matrices. Reduce grid resolution, history count, or trait count if rejected.

History panels support BM, BM-DRIFT, BMS, BMS-DRIFT, OU, OUM, OUMA, OUMV, OUMVA,
MV-BM, MV-OU, MV-OU-DIAG, and MV-OU-FULL. Multivariate histories preserve cross-trait covariance
and require positive-definite fitted diffusion covariance. LAMBDA, KAPPA, DELTA,
EB, and ACDC currently support node-summary figures but not history panels.

![Synthetic OUM example with a new simulated evolutionary history](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/asr-simulated-history.svg)

The example labels its synthetic trait `Trait value` and displays tip names vertically.
This is a synthetic, strictly bifurcating 16-tip example with three supplied regimes, not data from
the motivating paper. Its alpha, diffusion rate, and regime optima are fixed;
the right-hand history is unconditional. The missing observation at `Rattus_norvegicus_2` is imputed
in the middle panel. The [reproducible example](https://github.com/kfuku52/nwkit/tree/master/examples/asr_figure)
includes the input files and complete reproduction commands.

### Tip names below ASR and simulation

From GitHub version 0.43.9, add `--figure-trait-tip-labels yes` to place full tip
names in detached strips below ASR and simulation panels. The examples above
and below enable this option; the default is `no`. All three plot areas have
equal widths.

Each strip repeats tip values on the main plot's x scale, then uses thin,
regime-colored connectors to evenly spaced names sorted by value. This keeps
names out of the trajectories and confidence intervals. ASR uses posterior tip
means, including imputed tips. Simulation uses the first sampled history's tip
endpoints; the strip explicitly says “first history” when several are drawn.
The names remain unabridged. This option also works with
`asrcompare --figure-layout panels` and requires `--figure-out`.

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

The current example has eight species with two copies each. Its root is a
speciation, and three independent duplication nodes occur in the primate,
rodent, and bird clades. Every duplication has a speciation parent and two
speciation children, giving three explicit ancestor-to-descendant
**speciation -> duplication -> speciation** patterns. The shared species-overlap
classifier reports 3 duplications and 12 speciations across the 31-node binary
tree. Regime assignments are supplied separately: copy 1 remains baseline,
primate/bird copy 2 is high, and rodent copy 2 is low. All tips remain at depth 4.

The duplication depths are spread across 0.6 (birds), 2.0 (primates), and
3.5 (rodents), measured from the root. With tips at depth 4, the rodent
duplication lies near the terminal branches; its daughter speciations occur
at depths 3.75 and 3.8.

## Observed tip heatmap

Add `--figure-tip-heatmap yes` to show observed trait values as a heatmap below
the phylogeny (`no` is the default). Each cell is aligned to its tip label;
labels share a common baseline even for non-ultrametric trees, while branch
lengths and the depth axis remain unchanged. Purple marks the low end of each
trait's observed range and yellow the high end; gray means missing. ASR-imputed
values are not substituted into this observed-data heatmap.

Each trait has its own numeric color key. With multiple traits, numbered rows
match the numbered keys. `asrcompare --figure-layout panels` uses the same
observations and per-trait ranges for every model, so its heatmaps are directly
comparable. The strip displays the observed trait (or the effective weighted
observation when using replicate inputs), not the latent tip mean. Measurement
uncertainty remains in the ASR panel. Heatmaps only affect figures and require
`--figure-out`; comparison figures additionally require panel layout.

## Speciation and duplication circles


`asr` and `asrcompare --figure-layout panels` accept the same species parser
controls as `draw`: `--species-parser`, `--species-regex`, and
`--species-map-tsv`. With `--species-overlap-node-plot auto` (default), all tip
labels must be parseable before event colors are enabled. For example,
`Homo_sapiens_1` and `Homo_sapiens_2` both identify species `Homo_sapiens` under
the default parser. An overlap in species between child clades labels a branching
node as duplication (red); disjoint child species sets label it as speciation
(blue), using exactly the same heuristic and colors as `draw`.

Event circles appear at the corresponding nodes in the phylogeny, ASR, and
simulated-history panels. ASR interval bars match their node circle colors.
Branch colors and OU reference lines continue to
indicate supplied regimes. `--species-overlap-node-plot no` disables event
colors. `yes` classifies fully parsed subtrees even if other labels are missing
or unparseable; nodes depending on unparseable species remain unclassified.
These events are inferred from tip labels and topology, not trait values or
simulated paths, and do not discover regime shifts.

Simulation circles always mark the root and every original branching node,
including with event colors disabled. Each circle uses that history's sampled
node value; it is shared by incoming and daughter paths. Grid points and terminal
tips are not marked as branching events. Coincident sampled node values can
overlap, particularly with error-free conditioning or zero branch lengths.

## Compare model panels on one PDF page

The development checkout also supports a single-page model-panel PDF from
`asrcompare`:

```sh
nwkit asrcompare -i tree.nwk --input-rooted yes \
  --trait traits.tsv --state-column "Trait value" --figure-tip-heatmap yes --figure-trait-tip-labels yes --models BM,OU \
  -o comparison.tsv --figure-out model-panels.pdf \
  --figure-layout panels --figure-simulations 1 --seed 7
```

Each fitted model gets one row containing its phylogeny, all-node ASR summaries,
and sampled histories. Fits and posteriors are reused without refitting. Every
trait has its own pair of panels; its value limits are shared across models.
Headers show IC values and fit status, with ranks restricted to the stated
compatible likelihood/root comparison set. Failed or skipped automatic candidates
and equivalent aliases remain labeled rows with their reasons.

Use `--figure-simulation-mode conditional` for histories conditioned on observed
tips. The default is unconditional simulation. Omit `--figure-simulations` to show
just trees and ASR. Transformed models show ASR but label branch simulation as
unavailable. Simulation seeds are stable per model identity. `--figure-width`
and `--figure-height` set the entire page size in inches; defaults expand to fit
all models on one custom-size page. Automatic width reserves label spacing in
all equal-width columns; many tips and traits can produce a wide page. An
explicit width can crowd labels. Both standalone and comparison figures select
an installed font covering the tip and trait names.
The existing statistics table remains the
default `--figure-layout table`; panel layout currently requires continuous traits.
The PDF and comparison TSV are installed together after successful rendering.

![BM, OUM, and OU with ASR and simulated histories on one page](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/asr-model-comparison.png)

The synthetic example above uses fixed diffusion/alpha and supplied OUM optima;
it demonstrates plotting, not an unbiased model-selection experiment. BM uses a
flat-root likelihood and is not ranked against the stationary-root OU/OUM set.
The reproduction command and inputs are in the
[example guide](https://github.com/kfuku52/nwkit/blob/master/examples/asr_figure/README.md).

## References

- Lewis, P.O. (2001). [A Likelihood Approach to Estimating Phylogeny from Discrete Morphological Character Data](https://doi.org/10.1080/106351501753462876). *Systematic Biology* 50:913–925. Method: the Mk framework for discrete-character evolution.
- Felsenstein, J. (1985). [Phylogenies and the Comparative Method](https://doi.org/10.1086/284325). *The American Naturalist* 125:1–15. Methodological foundation for Brownian comparative models and phylogenetic covariance.
- Hansen, T.F. (1997). [Stabilizing Selection and the Comparative Analysis of Adaptation](https://doi.org/10.2307/2411186). *Evolution* 51:1341–1351. Model background: OU evolution and adaptive optima.
- Butler, M.A.; King, A.A. (2004). [Phylogenetic Comparative Analysis: A Modeling Approach for Adaptive Evolution](https://doi.org/10.1086/426002). *The American Naturalist* 164:683–695. Model background: branch regimes with different OU optima.
- Beaulieu, J.M.; O'Meara, B.C.; Donoghue, M.J. (2013). [Identifying Hidden Rate Changes in the Evolution of a Binary Morphological Character: The Evolution of Plant Habit in Campanulid Angiosperms](https://doi.org/10.1093/sysbio/syt034). *Systematic Biology* 62:725–737. Method: hidden rate classes for discrete traits.
- Huelsenbeck, J.P.; Nielsen, R.; Bollback, J.P. (2003). [Stochastic Mapping of Morphological Characters](https://doi.org/10.1080/10635150390192780). *Systematic Biology* 52:131–158. Method: stochastic character histories conditional on observed tip states.
- Ives, A.R.; Midford, P.E.; Garland, T. (2007). [Within-Species Variation and Measurement Error in Phylogenetic Comparative Methods](https://doi.org/10.1080/10635150701313830). *Systematic Biology* 56:252–270. Model background: sampling error and within-species variation in continuous traits.
