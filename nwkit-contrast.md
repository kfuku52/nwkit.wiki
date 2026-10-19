## Overview

`nwkit contrast` computes signed phylogenetic independent contrasts (PICs).
Without a reconciliation table it produces ordinary tree contrasts. With a
TSV from `nwkit reconcile`, it retains gene-tree event mappings, fixed
species-event orientation, lineage IDs, and coverage diagnostics needed by
reconciled PGLS.

## Ordinary species-trait contrasts

```sh
nwkit contrast \
  --infile species_tree.nwk \
  --trait traits.tsv \
  --columns body_size,temperature \
  --tree-id species \
  --outfile species_contrasts.tsv
```

The trait TSV must contain `leaf_name` and every selected numeric column.
Output uses raw contrasts plus `contrast_variance`; PGLS supplies the latter as
the evolutionary covariance rather than regressing standardized contrasts.

## Reconciled gene-expression contrasts

```sh
nwkit contrast \
  --infile gene_tree.nwk \
  --trait expression.tsv \
  --columns expression \
  --reconciliation reconciliation.tsv \
  --event-type speciation \
  --tree-id OG000001 \
  --biological-id sample_id \
  --batch sequencing_batch \
  --within-variance pooled \
  --sampling-covariance-out expression_sampling_covariance.tsv \
  --tip-summary-out expression_tip_summary.tsv \
  --outfile gene_contrasts.tsv
```

For eligible speciation events, the default requires complete sampling of both
species-tree daughter clades. Use `--speciation-coverage any` only as an
explicit sensitivity analysis. `--eligible-only auto` means `yes` for
speciation and `no` for other event selections.

The reconciliation and contrast trees must describe the same gene-tree
clades. Contrast branch lengths must be meaningful for the selected
evolutionary model. If reconciliation and contrast calculation use different
versions of a tree, their tip set and topology must remain compatible.

## Replicates and sampling covariance

- `--biological-id` identifies independent observations.
- `--technical-id` is nested within leaf and biological observation.
  Technical rows are rejected unless `--technical-aggregation mean` is
  explicitly selected, and never increase biological sample size.
- `--batch` fits a categorical observation-level fixed effect; confounded
  designs fail validation.
- `--within-variance pooled|leaf|known-se` selects pooled biological variance,
  leaf-specific variance, or supplied standard errors.

With replicates, `--sampling-covariance-out` is required. NWKIT propagates the
tip-mean covariance through the PIC coefficient matrix as `M = L D L'`, so
off-diagonal contrast covariance is retained. Up to 500 contrasts it writes
explicit covariance pairs; larger scalar analyses use sparse factor loadings
instead of materializing a dense matrix. `--tip-summary-out` records sample
counts, fitted means, standard errors, variance method, and batch status.

## Evolutionary models

Local contrast transforms support `brownian`, `lambda`, `ou`, `kappa`,
`delta`, `eb`, `acdc`, and `independent`. Parameterized models require a fixed
`--evolution-parameter` in the low-level command. Raw-input `nwkit regress` can
estimate these parameters automatically. `custom` covariance is available in
conventional tip-level PGLS but not local PICs because an arbitrary covariance
need not factor along tree edges.

See [`nwkit reconcile`](https://github.com/kfuku52/nwkit/wiki/nwkit-reconcile),
[`nwkit regress`](https://github.com/kfuku52/nwkit/wiki/nwkit-regress), and the
[mathematical RSC guide](https://github.com/kfuku52/nwkit/blob/master/docs/guides/RECONCILED_SPECIATION_CONTRAST_MATH.md).

## References

- Felsenstein, J. (1985). [Phylogenies and the Comparative Method](https://doi.org/10.1086/284325). *The American Naturalist* 125:1–15. Original method: phylogenetic independent contrasts.
- Ives, A.R.; Midford, P.E.; Garland, T. (2007). [Within-Species Variation and Measurement Error in Phylogenetic Comparative Methods](https://doi.org/10.1080/10635150701313830). *Systematic Biology* 56:252–270. Model background: propagating sampling error and within-species variation.
- Begum, T.; Robinson-Rechavi, M. (2021). [Special Care Is Needed in Applying Phylogenetic Comparative Methods to Gene Trees with Speciation and Duplication Nodes](https://doi.org/10.1093/molbev/msaa288). *Molecular Biology and Evolution* 38:1614–1626. Interpretation: why speciation and duplication events require distinct treatment in gene-tree comparative analyses.
