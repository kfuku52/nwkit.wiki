# Compare ancestral-state reconstruction models

Fit applicable models to the same tree and trait table, then compare their
information criteria within compatible likelihood and root-model groups.

```sh
nwkit asrcompare -i tree.nwk --trait traits.tsv --state-column body_mass \
  --models BM,OU --criterion aic -o comparison.tsv --figure-out comparison.pdf
```

The TSV records each candidate's fit status, comparison group and criterion.
Use the group column when interpreting ranks. Add `--figure-layout panels` and
`--figure-simulations 1` to compare fitted continuous histories and simulated
histories on the same scales.

[Model comparison and simulation diagnostics](https://github.com/kfuku52/nwkit/blob/master/docs/guides/ASR.md#model-comparison-and-simulation-diagnostics)
