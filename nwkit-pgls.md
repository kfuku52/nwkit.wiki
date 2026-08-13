# `nwkit pgls`

`nwkit pgls` supports three explicit workflows:

1. conventional tip-level PGLS from `--tree` and `--data`;
2. end-to-end reconciled analysis from gene tree, species tree, expression,
   and species traits; and
3. reconciled PGLS from precomputed `reconcile`/`contrast` tables.

Run `nwkit pgls -h` for the complete option list. Raw and precomputed modes
cannot be mixed.

## Conventional PGLS

```sh
nwkit pgls \
  --tree species_tree.dated.nwk \
  --data species_data.tsv \
  --responses expression \
  --predictors body_size,temperature \
  --evolution-model lambda \
  --outfile ordinary-pgls.tsv
```

Conventional Gaussian PGLS includes an intercept by default. Brownian, Pagel
lambda, fixed-root OU, kappa, delta, early-burst/ACDC, independent, and named
custom covariance models are supported. Parameterized models estimate their
shape by default or accept a fixed `--evolution-parameter`.

## Reconciled speciation-contrast mode

The end-to-end form reconciles the trees, calculates gene and species
contrasts, propagates replicate uncertainty, and fits the final model:

```sh
nwkit pgls \
  --gene-tree gene_tree.dated.nwk \
  --species-tree species_tree.dated.nwk \
  --expression expression.tsv \
  --species-traits species_traits.tsv \
  --responses expression \
  --predictors body_size \
  --biological-id sample_id \
  --predictor-biological-id sample_id \
  --tree-id OG000001 \
  --model hierarchical \
  --event-weighting equal \
  --out-prefix OG000001
```

`--out-prefix` writes an atomic, inspectable bundle containing reconciliation,
gene and species contrasts, sampling-covariance sidecars, tip summaries,
coefficients, and requested random-effect or sensitivity outputs.

To reuse precomputed stages:

```sh
nwkit pgls \
  --infile gene_contrasts.tsv \
  --predictor-contrasts species_contrasts.tsv \
  --response-sampling-covariance expression_sampling_covariance.tsv \
  --predictor-sampling-covariance body_size_sampling_covariance.tsv \
  --responses expression \
  --predictors body_size \
  --model hierarchical \
  --random-effects-out random_effects.tsv \
  --outfile pgls.tsv
```

The join is validated by stable species-event, descendant-taxa, numerator, and
denominator identifiers. A predictor covariance sidecar must cover every
selected predictor; missing traits or events are errors rather than silently
exact observations.

## Paralog pseudoreplication and hierarchical effects

An ancient duplication can make several gene speciation nodes correspond to
one species split. NWKIT preserves each expression contrast, while
`--event-weighting equal` gives every unique `species_event_id` the same total
weight. Residual degrees of freedom use the number of species events, not the
number of gene-tree rows.

The default `--model hierarchical` can include, when identifiable:

- a species-event random response shared by paralogs at the same split; and
- partially pooled random slopes for `lineage_clade_id`.

Lineage-slope variance is fitted separately for each source predictor group.
Columns of a categorical predictor are kept together and whitened by their
event-weighted second moment. Continuous unit changes and invertible factor
recodings therefore leave the likelihood unchanged; reported variances and
intervals are converted back to the supplied coefficient units.

`--model replicate-reml` omits event and lineage random effects but retains
evolutionary and replicate sampling covariance. `legacy` is the earlier
species-event-cluster HC1 estimator and is intended only for sensitivity
analysis.

The equal-event Gaussian objective is an event-balanced pseudo-likelihood.
Without an event random effect, its determinant term uses the marginal
variance of each event mean, including shared predictor uncertainty. With an
event random effect, a within-event composite determinant preserves the
information needed to distinguish within-event residual from between-event
variance. Bootstrap and lineage likelihood refits reuse exactly the fitted
objective.

## Response and predictor replicates

Both roles independently support biological/technical IDs, batch effects,
pooled or leaf-specific variance, and known SEs. Uncertain continuous
predictors are conditioned on a species-tree evolutionary model and their
posterior covariance enters the response likelihood. This errors-in-variables
model avoids treating noisy species means as exact and is fitted by ML because
its covariance depends on the slope.

Categorical predictor replicates use
`--categorical-replicate-policy latent` to propagate the empirical factor mean
and its full cross-column covariance. This is a Gaussian moment approximation
on the linear predictor, not enumeration of all discrete latent states.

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

Tree-structured non-Gaussian and multivariate paths are routinely validated
through 5,000 tips. Gaussian diagonal-plus-low-rank covariance stays
structured; large replicate sidecars use sparse factor loadings. General dense
Gaussian covariance is limited to 2,000 observations by default. Unsupported
dense fallbacks require `--allow-large-dense yes`, report the expected memory,
and attempt the allocation rather than changing the likelihood at an arbitrary
tip count.

For full schemas, model equations, output interpretation, and limitations see
[Conventional PGLS and reconciled speciation contrasts](https://github.com/kfuku52/nwkit/blob/master/RECONCILED_CONTRASTS.md)
and the [mathematical RSC guide](https://github.com/kfuku52/nwkit/blob/master/RECONCILED_SPECIATION_CONTRAST_MATH.md).
