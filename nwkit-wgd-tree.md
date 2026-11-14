## Overview

`nwkit wgd-tree` evaluates a fixed rooted binary gene topology under the
background and single-doubling fits from
[`wgd-count`](https://github.com/kfuku52/nwkit/wiki/nwkit-wgd-count). It reports
conditional node-origin assignments, without refitting parameters to the gene
tree or using gene branch lengths or sequence likelihood.

## Basic use

```sh
nwkit wgd-tree --infile gene.nwk --input-rooted yes \
  --species-tree species.nwk --count-model count-model.json \
  --tree-id family01 --outfile origins.tsv --model-out likelihood.json
```

## Inputs and assumptions

The count-model JSON must include full species-tree identity. Tips, clades,
parentage, and branch lengths must match the supplied species tree; harmless
child reordering is accepted. Gene tips must be unique and map to species tips
through the shared species parser, `--species-regex`, or `--species-map-tsv`.

Gene and species rooting declarations are independent: `--input-rooted` and
`--species-tree-rooted` default to `auto`. Explicitly unrooted trees fail unless
the user overrides their declaration; an override does not reroot the tree.
Unmatched species, unresolved gene polytomies, transfers, and non-doubling
candidates are unsupported. The default limit is 128 observed gene tips.
Unsupported inputs and numerical failures stop, without a weaker fallback.

## Likelihood and assignments

The dynamic program integrates linear duplication/loss, species splitting,
tip detection, gamma family-rate categories, retained WGD, and extinct lineages.
Extinction/survival and the positive-geometric ancestral-count prior match the
count model. An explicit unit-length Yule root stem with rate `log(root_mean)`
defines ancestral topology probabilities. Species-colored unordered gene
topologies include their orientation multiplicity.
When the fitted root mean is exactly one, a family observed in both root
lineages must separate them at its gene-tree root. A crossing topology has zero
probability under that fit and is reported explicitly.

In Python, `TopologyLikelihood.evaluate(..., origins=False)` evaluates the
same likelihood without propagating node-origin markers; the CLI's node
assignments are unchanged.

Branch transport is analytic, using positive finite polynomials and log-space
convolutions, not a time grid or truncated latent-copy sum. Node markers track
the WGD split contribution. Mixtures use ratios of weighted likelihood sums,
with ascertainment applied after category averaging. `--ascertainment observed`
and `root-clades` describe gene-tree selection, not arbitrary count filtering.

Count models can include fixed background doublings. Their clade IDs identify
them on the supplied species tree; they are in both likelihoods but do not
add origin probability to the additional candidate.

`conditional_wgd_probability` means latent node origin **given this topology,
supplied parameters, root prior, sampling, and one specified candidate doubling**.
It is not a probability that WGD occurred, a parameter/tree posterior, a Bayes
factor, or an independent calibrated test. Likelihood differences also depend
on separately supplied count-fit parameters. All internal gene nodes are
reported, including those not called duplications by LCA reconciliation.

## Outputs and numerical checks

The TSV contains gene-clade/branch IDs, candidate likelihoods, node assignments,
and their conditional meaning. JSON records background/candidate results,
precision comparisons, and limitations. By default all count candidates are
evaluated; `--event-ids` restricts stable species-clade identifiers.

Double and platform-dependent extended arithmetic must agree within
`--tolerance` and `--origin-tolerance`. The differences diagnose numerical
sensitivity, not certified roundoff bounds; checks are less informative where
extended arithmetic adds no precision. Related outputs are staged together and
cannot overwrite inputs. Only the primary TSV supports stdout, and at most one
gene/species/model input can own stdin.

## Scope and evidence

Later family origins, ILS, HGT, allopolyploid donor trees, triplication polytomy
resolution, gene-tree ensembles, and joint multiple events are not modeled.
This is an experimental independent implementation, not a claim of Whale
equivalence or robustness to uncertain topology/parameters.

The [full guide](https://github.com/kfuku52/nwkit/blob/master/docs/guides/WGD_TREE.md)
links analytic limits, independent count/topology sums, ODE branch-transport
references, marked-origin histories, and numerical regressions. The
[scientific audit](https://github.com/kfuku52/nwkit/blob/master/docs/validation/WGD_SCIENTIFIC_VALIDATION.md)
separates bounded implementation evidence from biological adoption claims.
