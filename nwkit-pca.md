# Phylogenetic principal components

Fit phylogenetic PCA to at least two numeric traits with rows keyed by
`leaf_name`. The default BM covariance uses shared root-to-MRCA distances.
Use `--mode corr` for correlation scaling or select `--model LAMBDA` to fit a
shared Pagel's lambda across traits.

```sh
nwkit pca -i examples/pca/tree.nwk --trait examples/pca/traits.tsv \
  --columns size,shape,performance --mode corr \
  -o scores.tsv --loadings-out loadings.tsv --eigenvalues-out eigenvalues.tsv \
  --model-out pca.json --ancestral-out ancestors.tsv --figure-out morphospace.png
```

Scores are the observed species' PC coordinates. The ancestral output and
figure give conditional ancestral PC estimates using the fitted model. The
examples paths are relative to the source checkout.

[Model options, coefficients and uncertainty](https://github.com/kfuku52/nwkit/blob/master/docs/guides/PCA.md)
