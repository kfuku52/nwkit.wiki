## Overview

`nwkit ksrate` places species nodes on each focal species' synonymous-distance
scale using ortholog Ks comparisons. It is native trio-based rate correction,
not the external ksrates program, a WGD detector, or an absolute-age model.

## Basic use

```sh
nwkit ksrate --infile species.nwk --ks-tsv ortholog-ks.tsv \
  --outfile node-ks.tsv --trios-out trios.tsv --model-out ks-model.json \
  --bootstrap 199 --seed 71
```

## Inputs and estimator

The species tree must be rooted, have unique named tips, and contain no unary
nodes. Its branch lengths are not used. The TSV has
`species_a,species_b,family_id,ks`: one representative ortholog distance for
each unordered species pair and family. IDs are literal strings. Duplicate
pair/family rows, absent species, within-species pairs, negative/nonfinite Ks,
and malformed tables fail. Select and audit representatives upstream instead
of overweighting high-copy families.

For focal F, sister S, and outgroup O outside their ancestral species clade:

```text
corrected node Ks = Ks(F,S) + Ks(F,O) - Ks(S,O)
```

Under additivity this is twice the synonymous distance from the F/S ancestor
to F. Pair distances are medians across families; node corrections are medians
across complete sister/outgroup trios. Medians need not be additive; this is not
an ortholog-Ks mode estimator or a fitted substitution tree.

All tips are focal by default; `--focals` restricts them. Outgroups default to
the node's immediate parent clade; `--outgroup-policy all` includes all tips
outside the node. The root has no external outgroup and remains unresolved.
A work bound rejects more than 100,000 trios.

## Uncertainty and diagnostics

The default family bootstrap resamples shared family IDs jointly across pairs,
preserving their observed dependence. `--ci-method family-bootstrap-percentile`
gives approximate finite-sample intervals, which can under-cover for medians
with modest family counts. `--bootstrap 0` omits these intervals. If any draw
cannot estimate a node, its percentile interval is unavailable; incomplete
draws are not silently discarded.

`--ci-method pair-median-bonferroni` instead uses conservative binomial
order-statistic bounds with the total error budget divided over all used pairs,
propagated through the trio formula and node median. Under iid independent
family observations within each pair, all reported population corrections have
simultaneous coverage at least `--ci-level`; dependence across pairs is allowed.
It works without bootstrap draws. Too few families can make intervals
unavailable; they can also be much wider than percentile intervals.

Both methods condition on the tree, family definitions, selected representatives,
and Ks estimates. Neither guarantees biological correctness or captures all
alignment, saturation, gene-conversion, model, or topology uncertainty. These
are not posterior probabilities or genome-event age intervals.

Missing comparisons remain missing. Negative raw corrections and nonmonotone
older/younger node distances are retained as diagnostics, not clipped or hidden
by a clock/isotonic fit. A negative node median has unavailable `corrected_ks`.
Percentile endpoints refer to raw corrections and may also be negative.

## Outputs and references

The primary TSV includes focal species, stable species-clade event IDs, input
branch IDs, raw/usable corrections, interval method/endpoints, draw/trio counts,
monotonicity, and status. The trio TSV preserves all three pair medians and
family counts. JSON records estimator, formula, seed, bootstrap unit, and limits.
Related files are staged together and protected against input aliases; only the
primary TSV supports stdout.

See the [full guide](https://github.com/kfuku52/nwkit/blob/master/docs/guides/KSRATE.md)
and [scientific audit](https://github.com/kfuku52/nwkit/blob/master/docs/validation/WGD_SCIENTIFIC_VALIDATION.md)
for worked examples and interval evidence. The correction is motivated by
[Sensalari et al. (2022)](https://doi.org/10.1093/bioinformatics/btab602);
the conservative median construction uses
[binomial order statistics](https://itl.nist.gov/div898/software/dataplot/refman1/auxillar/mediancl.htm).
