# Compare RADTE species-age analyses

Compare three saved `radte` results for one gene family: fixed species ages,
variable ages within bounds, and an ensemble of species chronograms. Use the
same reference trees, reconciliation, external evidence and fitting settings
in the three analyses.

```sh
nwkit radte-compare --fixed-prefix fixed --bounded-prefix bounded \
  --ensemble-prefix ensemble --species-tree species.nwk --out-prefix comparison
```

The command reads completed runs. It writes a PDF on a common time axis,
comparison and uncertainty-component TSVs, and a manifest. Variability of point
estimates over input chronograms and within-fit interval widths are reported
separately.

[RADTE](https://github.com/kfuku52/nwkit/wiki/nwkit-radte) ·
[Preparing the three runs and interpreting uncertainty](https://github.com/kfuku52/nwkit/blob/master/docs/guides/RADTE_SPECIES_UNCERTAINTY.md)
