# Simulate correlated OU shifts

Simulate continuous traits from a fitted native OU-shift model on the same tree,
or supply generating parameters in JSON with `--parameters`.

```sh
nwkit shift-simulate --input-rooted yes --infile dated.nwk \
  --model-in shifts.json --replicates 100 --seed 19 \
  --outfile simulations.tsv --truth-out fitted-truth.json
```

The TSV contains observed simulated traits. The truth JSON records the
generating parameters and shifts. Add `--latent-out latent.tsv` for simulated
latent states at every node. In multi-replicate output, use the zero-based
`replicate` column to select a dataset before fitting it with `nwkit shift`.

[Model and parameter formats](https://github.com/kfuku52/nwkit/blob/master/docs/guides/SHIFT_COVARIANCE.md#simulation) ·
[Fit OU shifts](https://github.com/kfuku52/nwkit/wiki/nwkit-shift)
