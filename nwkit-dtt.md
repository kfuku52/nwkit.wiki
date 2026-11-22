# Disparity through time

Compare the continuous-trait disparity within surviving clades from the crown
root to the present. Use a rooted ultrametric tree and a table keyed by
`leaf_name`. Select one trait for a scalar curve or several for a joint curve.

```sh
nwkit dtt -i examples/dtt/tree.nwk --trait examples/dtt/traits.tsv \
  --columns size,shape --n-sim 999 --seed 42 --threads 2 \
  -o dtt.tsv --summary-out summary.tsv --figure-out dtt.png
```

With simulations enabled, the curve is compared with a Brownian-motion
envelope. The summary reports the morphological disparity index (MDI), the
integrated difference between the observed curve and the simulated median.
The example paths are relative to the source checkout.

[Inputs, event timing and the Brownian comparison](https://github.com/kfuku52/nwkit/blob/master/docs/guides/DTT.md)
