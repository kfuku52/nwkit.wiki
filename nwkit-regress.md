## Overview

`nwkit regress` fits phylogeny-aware regressions, including Gaussian PGLS and
non-Gaussian phylogenetic GLMMs. It supports three explicit workflows:

1. conventional tip-level regression from `--tree` and `--data`;
2. end-to-end reconciled analysis from gene tree, species tree, expression,
   and species traits; and
3. reconciled PGLS from precomputed `reconcile`/`contrast` tables.

Run `nwkit regress -h` for the complete option list. Primary input paths select
exactly one workflow; modeling and output options never select a workflow, and
inputs from different workflows cannot be mixed.

| Goal | Required inputs |
| --- | --- |
| Conventional tip-level regression | `--tree`, `--data`, `--responses`, and `--predictors` |
| End-to-end reconciled regression | exactly one of `--gene-tree` or `--gene-tree-ensemble`, plus `--species-tree`, `--expression`, `--species-traits`, `--tree-id`, `--responses`, and `--predictors` |
| Fit precomputed reconciled contrasts | `--response-contrasts`, `--predictor-contrasts`, `--responses`, and `--predictors` |

Tip-level expression and trait tables use a `leaf_name` column. Replicate-aware
tables add the biological, technical, batch, SE, or sample-size columns named
by the corresponding command-line options. The main output is a TSV with one
coefficient row per fitted response–predictor term, including estimates,
uncertainty, test statistics, and model metadata. End-to-end `--out-prefix`
also writes inspectable intermediate reconciliation and contrast tables.

Response and predictor types, factor encoding, replicate aggregation, and
coefficient regularization require original tip observations. They are
available in conventional and end-to-end workflows and are rejected in the
precomputed workflow. Reconciled-model, event-weighting, lineage, random-effect,
inference, and computational controls are grouped separately in the command
help so their scope is explicit.

## Conventional tip-level regression

```sh
nwkit regress \
  --tree species_tree.nwk \
  --data data.tsv \
  --responses expression \
  --predictors body_size \
  --evolution-model brownian \
  --outfile ordinary-pgls.tsv
```

Minimal `species_tree.nwk`:

```text
((A:1,B:1):1,(C:1,(D:1,E:1):1):1);
```

Minimal `data.tsv`:

| leaf_name | expression | body_size |
| --- | ---: | ---: |
| A | 1.0 | 1.0 |
| B | 2.0 | 1.5 |
| C | 1.2 | 2.0 |
| D | 3.0 | 2.5 |
| E | 2.7 | 3.0 |

For a five-tip example tree, selected output columns are as follows (values
shown rounded; the TSV retains full precision and additional model metadata):

| response | term | coefficient | standard_error | p_value | n_species |
| --- | --- | ---: | ---: | ---: | ---: |
| expression | (intercept) | -0.0019 | 1.1746 | 0.9988 | 5 |
| expression | body_size | 0.9534 | 0.6079 | 0.2148 | 5 |

Conventional Gaussian PGLS includes an intercept by default. Brownian, Pagel
lambda, fixed-root OU, kappa, delta, early-burst/ACDC, independent, and named
custom covariance models are supported. Parameterized models estimate their
shape by default or accept a fixed `--evolution-parameter`.

## Reconciled speciation-contrast mode

The end-to-end form reconciles the trees, calculates gene and species
contrasts, propagates replicate uncertainty, and fits the final model:

```sh
nwkit regress \
  --gene-tree gene_tree.nwk \
  --species-tree species_tree.nwk \
  --expression expression.tsv \
  --species-traits traits.tsv \
  --responses expression \
  --predictors body_size \
  --response-biological-id sample_id \
  --predictor-biological-id sample_id \
  --tree-id OG000001 \
  --reconciled-model hierarchical \
  --event-weighting event \
  --out-prefix OG000001
```

`--out-prefix` writes an inspectable bundle containing reconciliation,
gene and species contrasts, sampling-covariance sidecars, tip summaries,
coefficients in `.regression.tsv`, and requested random-effect or sensitivity
outputs. Its internal transaction lock ends in `.regression-bundle.lock`.

Files are staged before installation and replaced individually. Handled
installation failures restore previous files and remove newly installed ones;
recovery backups are retained if restoration itself fails. This does not
guarantee atomic replacement of the entire bundle after a crash or forced
termination. Locks coordinate NWKIT writers; external readers can observe an
intermediate set of files. See the
[output-protection contract](https://github.com/kfuku52/nwkit/blob/master/docs/guides/CLI_TSV_CONVENTIONS.md#protecting-related-outputs).

To reuse precomputed stages:

```sh
nwkit regress \
  --response-contrasts gene_contrasts.tsv \
  --predictor-contrasts species_contrasts.tsv \
  --response-sampling-covariance expression_sampling_covariance.tsv \
  --predictor-sampling-covariance body_size_sampling_covariance.tsv \
  --responses expression \
  --predictors body_size \
  --reconciled-model hierarchical \
  --random-effects-out random_effects.tsv \
  --outfile regression.tsv
```

The join is validated by stable species-event, descendant-taxa, numerator, and
denominator identifiers. If a predictor covariance sidecar is supplied, it
must cover every selected predictor; missing traits or events are errors rather
than silently exact observations.

## Paralog pseudoreplication and hierarchical effects

An ancient duplication can make several gene speciation nodes correspond to
one species split. NWKIT preserves each expression contrast, while
`--event-weighting event` gives every unique `species_event_id` the same total
weight. Residual degrees of freedom use the number of species events, not the
number of gene-tree rows.

The default `--reconciled-model hierarchical` can include, when identifiable:

- a species-event random response shared by paralogs at the same split; and
- partially pooled random slopes for `lineage_clade_id`.

Lineage-slope variance is fitted separately for each source predictor group
with a scale-invariant parameterization. Columns derived from one categorical
predictor remain grouped, so changing a reference level or applying an
invertible recoding does not create unrelated lineage effects. Reported
coefficients and intervals use the supplied units.

`--reconciled-model replicate-reml` omits event and lineage random effects but
retains evolutionary and replicate sampling covariance.
`--reconciled-model cluster-hc1` is the earlier species-event-cluster HC1
estimator and is intended only for sensitivity analysis.

The equal-event Gaussian fit uses an event-balanced pseudo-likelihood, and all
bootstrap and lineage refits reuse the same objective. The complete equations
and determinant treatment are documented in the mathematical guide linked
below.

## Response and predictor replicates

Both roles independently support biological/technical IDs, batch effects,
pooled or leaf-specific variance, and known SEs. Uncertain continuous
predictors are conditioned on a species-tree evolutionary model and their
posterior covariance enters the response likelihood. This errors-in-variables
model avoids treating noisy species means as exact and is fitted by ML because
its covariance depends on the slope.

Categorical predictor replicates use
`--predictor-categorical-replicate-policy latent` to propagate the empirical
factor mean and its full cross-column covariance. References and coding use
`--predictor-reference` and `--predictor-factor-coding`. This is a Gaussian
moment approximation on the linear predictor, not enumeration of all discrete
latent states.

## Response families and inference

Responses can be Gaussian, binomial, multinomial, ordinal, Poisson,
negative-binomial, zero-inflated or hurdle counts, Gamma, lognormal, beta,
beta-binomial, or censored Gaussian. Binary unordered responses use logit;
multilevel unordered responses use reference-category multinomial logit; and
ordered responses use cumulative logit. Non-Gaussian fits use sparse Laplace
likelihoods and ML.

Available inference includes Wald, parametric bootstrap, likelihood ratio, and
profile likelihood where supported. `--lineage-inference` tests slope
heterogeneity and the joint fixed-plus-lineage effect per predictor group.
`--lineage-leave-one-out` and categorical stochastic-map origin diagnostics
provide localization sensitivity analyses rather than causal timing claims.

## Scalability and dense fallbacks

Tree-structured non-Gaussian and multivariate paths use sparse or, where the
covariance permits it, diagonal-plus-low-rank calculations. The CLI's current
warning threshold is 5,000 tips; larger fits are attempted instead of
switching likelihoods or failing solely because of tip count. This threshold
is not a runtime guarantee: time and memory depend on the response family,
number of traits and levels, replicate sidecars, and optimizer behavior.
General dense Gaussian covariance is limited to 2,000 observations by
default. Dense fallbacks above their guard require
`--allow-large-dense yes`, report expected memory, and attempt the requested
allocation without changing the likelihood.

For full schemas, model equations, output interpretation, and limitations see
[Phylogenetic regression and reconciled speciation contrasts](https://github.com/kfuku52/nwkit/blob/master/docs/guides/PHYLOGENETIC_REGRESSION.md)
and the [mathematical RSC guide](https://github.com/kfuku52/nwkit/blob/master/docs/guides/RECONCILED_SPECIATION_CONTRAST_MATH.md).

## References

- Felsenstein, J. (1985). [Phylogenies and the Comparative Method](https://doi.org/10.1086/284325). *The American Naturalist* 125:1–15. Foundation: accounting for shared evolutionary history.
- Martins, E.P.; Hansen, T.F. (1997). [Phylogenies and the Comparative Method: A General Approach to Incorporating Phylogenetic Information into the Analysis of Interspecific Data](https://doi.org/10.1086/286013). *The American Naturalist* 149:646–667. Method: phylogenetic generalized least squares and covariance modeling.
- Hadfield, J.D.; Nakagawa, S. (2010). [General quantitative genetic methods for comparative biology: phylogenies, taxonomies and multi-trait models for continuous and categorical characters](https://doi.org/10.1111/j.1420-9101.2009.01915.x). *Journal of Evolutionary Biology* 23:494–508. Model background: phylogenetic mixed models for continuous and categorical traits; NWKIT’s numerical fitting procedure is independent.
- Ives, A.R.; Midford, P.E.; Garland, T. (2007). [Within-Species Variation and Measurement Error in Phylogenetic Comparative Methods](https://doi.org/10.1080/10635150701313830). *Systematic Biology* 56:252–270. Model background: sampling error and within-species variation.
- Begum, T.; Robinson-Rechavi, M. (2021). [Special Care Is Needed in Applying Phylogenetic Comparative Methods to Gene Trees with Speciation and Duplication Nodes](https://doi.org/10.1093/molbev/msaa288). *Molecular Biology and Evolution* 38:1614–1626. Interpretation of comparative analyses containing both speciation and duplication nodes.
