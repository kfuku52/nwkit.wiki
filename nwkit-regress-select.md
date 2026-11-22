# Exploratory phylogenetic predictor selection

Fit phylogenetic lasso or elastic-net models and evaluate held-out predictions
with nested group cross-validation. Supply a species-keyed response and
predictor table plus a table assigning species to cross-validation groups.
Gaussian, numeric binary, Poisson and negative-binomial responses are supported.

```sh
nwkit regress-select --tree examples/regression_selection/tree.nwk \
  --data examples/regression_selection/data.tsv --response trait \
  --predictor-file examples/regression_selection/predictors.txt --family gaussian \
  --folds examples/regression_selection/folds.tsv \
  --strengths 1,0.1,0.01 --l1-ratios 1,0.5 --out-prefix results/selection
```

Use the held-out metrics and selection frequencies to evaluate prediction and
stability. For prespecified coefficient tests, use `nwkit regress`. The example
paths are relative to the source checkout.

[Fold schema, estimators and output tables](https://github.com/kfuku52/nwkit/blob/master/docs/guides/REGRESSION_SELECTION.md) ·
[Phylogenetic regression](https://github.com/kfuku52/nwkit/wiki/nwkit-regress)
