## Overview

`nwkit wgd-count` searches species-tree branches for one retained genome
multiplication at a time under a native duplication/loss (DL) gene-count model.
It is experimental, does not require a known WGD branch, and does not infer
multiplicity. Count support alone is not a WGD conclusion or an event posterior.

## Basic use

```sh
nwkit wgd-count --infile species.nwk --counts families.tsv \
  --bootstrap 199 --seed 71 --outfile events.tsv --model-out count-model.json
```

With default `--bootstrap 0`, candidates are exploratory: p-values are `NA`
and `count_support=not_calibrated`. Bootstrap scans can be computationally
expensive; more draws improve Monte Carlo precision, not model adequacy.
With `--model-out`, `--background-adequacy-draws 999` optionally compares
observed tip means, zero- and multiple-copy rates, and clade/complement copy
contrasts with the fitted background. It preserves missingness and selection,
reports descriptive simulation ranges and joint discrepancies, and leaves
WGD P-values and candidate decisions unchanged.

## Input contract

The rooted species tree needs unique named tips and finite non-root lengths
in consistent units. Polytomies are allowed; unary nodes are not. The count TSV
has `family_id` and exactly one column per species tip:

```text
family_id	A	B	C
f001	2	2	1
f002	1	NA	0
```

Families have unique nonempty IDs and nonnegative integer counts. `0` means an
observed absence; missing markers mean unavailable data. Each family must have
at least one observed copy and descend from a family present at the species
root. Later family origins, HGT, arbitrary family splitting/merging, and extra
count-pattern filters are not modeled.

The default likelihood conditions on observation, separately for each
missingness mask. `--ascertainment root-clades` requires observed copies in
every immediate root-child clade; every supplied row must satisfy this selection.
`--detection-tsv` supplies known binomial tip-detection probabilities in `(0,1]`
for all species, rather than estimating annotation completeness.

## Model and calibration

Background DL rates default to separate terminal/internal regimes;
`--rate-model homogeneous` or `--rate-groups-tsv` selects other regimes. Family
rates use four fixed mean-one gamma categories by default, not fitted continuous
gamma integration. `--family-gamma-shape none` makes family rates homogeneous.
Root copy counts have an estimated positive-geometric prior.

A multiplication with factor `m` and retention `q` transforms `n` copies into
`n + Binomial(n*(m-1),q)`. This retains original copies, followed by ordinary
DL; it is not a correlated chromosome-loss model. Default candidate fractions
`.25,.5,.75` measure placement from the branch parent. Each fit has one event,
not a joint multiple-event history or dated-event interval.

To condition on externally specified events, provide `--fixed-events-tsv`
with `branch_id`, `retention`, `event_fraction`, and `multiplicity`. Fixed
branches are excluded from the additional-event search. Their pulses are
kept in the background, candidate, branch-burst, and null simulation; JSON
records `fixed_background_events`. The analysis does not account for selecting
those events from the same data. `wgd-tree` accepts fixed background doublings
and assigns origins only to the additional candidate.

The null parametric bootstrap refits the null and repeats the entire selected
branch/fraction search, preserving detection and missingness. Corrected
p-values use the simulated maximum statistic and `(1+exceedances)/(1+draws)`.
Failed refits abort, not silently reduce the draw count. This is plug-in,
model-conditional calibration, not guaranteed composite-null error control.
`--scan-workers` parallelizes observed candidate fitting; `--bootstrap-workers`
parallelizes null refits in a separate phase. Use one BLAS thread per worker.
`--bootstrap-checkpoint` saves completed draws and permits resuming with the
same inputs, search, seed, and implementation. The draw target may increase
but may not decrease. Choose the target independently of interim P-values.
The file must be separate from the result TSV and model JSON, and the observed
fit is recomputed before reuse.

`bootstrap_tail_audit` in the model JSON includes an exceedance count and a
pointwise exact 95% interval for the simulated tail probability. An interval
overlapping `--alpha` flags limited Monte Carlo precision, not uncertainty in a
biological event posterior. It does not change the TSV support call.

An independently fitted branch-burst DL alternative gives
`burst_minus_event_aic`. It is a diagnostic, not a calibrated test against
arbitrary small-scale duplication heterogeneity. `count_supported_conditional`
requires both a bootstrap p-value at/below `--alpha` and a positive diagnostic.

## Outputs and limitations

The primary TSV includes stable species-clade event IDs, input branch IDs,
event fraction/retention, likelihoods, bootstrap p-values and Monte Carlo SE,
branch-burst diagnostics, numerical errors, and explicit support status. The
JSON preserves fitted parameters, tree identity, observation assumptions,
search, state checks, seed, and limits; it is the input to
[`wgd-tree`](https://github.com/kfuku52/nwkit/wiki/nwkit-wgd-tree).

Truncation is checked by doubling count states without renormalizing omitted
mass. If `--max-states` cannot contain the first doubling, the command reports
the largest observed count, its family and tip, and the minimum required bound.
Failed fits or convergence checks stop the command. Inspect all three
event/background/branch-burst nuisance-bound flags; one unbounded fit does not
certify the others. Related files are staged together and cannot replace inputs;
only the primary TSV supports stdout.

Synteny, family-definition quality, detection, and rate sensitivity remain
necessary. Count fits cannot classify individual gene duplications or identify
an allopolyploid donor network. The
[scientific audit](https://github.com/kfuku52/nwkit/blob/master/docs/validation/WGD_SCIENTIFIC_VALIDATION.md)
includes a small deliberately misspecified SSD pilot where the AIC diagnostic
still admitted conditional support; it does not establish population error rates.

See the [full guide](https://github.com/kfuku52/nwkit/blob/master/docs/guides/WGD_COUNT.md)
for model equations, selection, and schemas. Foundations include
[Rabier, Ta and Ane (2014)](https://doi.org/10.1093/molbev/mst263) and
[Zwaenepoel and Van de Peer (2020)](https://doi.org/10.1093/molbev/msaa111);
this implementation does not claim software or inferential equivalence.
