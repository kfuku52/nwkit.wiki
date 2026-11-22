# Estimate phylogenetic signal

Estimate Blomberg's K and Pagel's lambda for continuous observations on a
rooted tree. Use a table keyed by `leaf_name` and select numeric trait columns.

```sh
nwkit signal -i examples/signal/tree.nwk --trait examples/signal/traits.tsv \
  --columns clustered,mixed --n-sim 999 --seed 1 -o signal.tsv
```

The TSV reports trait-level estimates, tests and per-method BH adjustments.
Use `--standard-error-column` to supply known sampling errors and
`--lambda-test bootstrap` to calibrate the lambda test by simulation.
The example paths are relative to the source checkout.

[Inputs, tests and interpretation](https://github.com/kfuku52/nwkit/blob/master/docs/guides/SIGNAL.md)
