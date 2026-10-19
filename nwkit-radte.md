## Overview

`nwkit radte` estimates ages on a rooted, reconciled gene tree. Gene-tree
speciation nodes mapped to the same species event share exactly one age,
including in uncertainty samples. Duplication nodes retain separate ages.
The default native backend requires neither R, Notung, nor MCMCTree.

The native estimator is **experimental**. Its conditional estimates and
intervals are not MCMC posteriors, and broad accuracy and interval-coverage
validation remains necessary. See the [complete guide](https://github.com/kfuku52/nwkit/blob/master/docs/guides/RADTE.md),
[mathematical derivation](https://github.com/kfuku52/nwkit/blob/master/docs/guides/RADTE_MATH.md),
and [validation results and limitations](https://github.com/kfuku52/nwkit/blob/master/docs/validation/RADTE_VALIDATION.md).

This page describes the implementation included in default-branch version
0.43.12. Packaged releases may lag behind; check `nwkit --version`.

## Minimal example

Create three input files in a working directory:

```sh
printf '%s\n' '((A_1:0.1,B_1:0.1)S1:0.1,(A_2:0.2,B_2:0.2)S2:0.2)D;' > gene.nwk
printf '%s\n' '(A:10,B:10)AB;' > species.nwk
printf 'leaf_name\tspecies_label\nA_1\tA\nA_2\tA\nB_1\tB\nB_2\tB\n' > species-map.tsv

nwkit radte --gene-tree gene.nwk --species-tree species.nwk \
  --species-map-tsv species-map.tsv --reconcile lca \
  --max-age 30 --out-prefix results/family
```

The two speciation nodes have age 10 and the duplication has an estimated age
of approximately 20. Species-tree branch lengths define the time unit; gene-tree
branch lengths are substitutions per site. Ready-made files are also available
in the [example directory](https://github.com/kfuku52/nwkit/tree/master/examples/radte).

## Inputs and reconciliation

Both trees must be rooted and binary. The species tree must be ultrametric,
with finite positive branch lengths; all tips have age zero. Gene-tree branch
lengths must also be finite and positive. The alignment, when provided, must
contain exactly the gene-tree tips.

Choose one reconciliation route:

- `--generax-nhx family.nhx`: use GeneRax `S` and `D` annotations directly.
- `--gene-tree family.nwk --reconcile lca`: run native duplication/loss LCA reconciliation.
- `--gene-tree family.nwk --reconciliation events.tsv`: reuse a
  [`nwkit reconcile`](https://github.com/kfuku52/nwkit/wiki/nwkit-reconcile) table or a RADTE `.events.tsv` table.
- `--gene-tree family.nwk --notung-parsable family.parsable.txt`: read existing Notung output.

Transfer and unresolved events are unsupported. Reconciliation is conditioned
on the supplied rooted topology; native LCA is not a GeneRax topology search or
an incomplete-lineage-sorting model.

Species ages default to the supplied chronogram. Use
`--species-node-bounds-tsv bounds.tsv` with `node`, `age_min`, and `age_max`
columns to supply hard bounds for unambiguously named species nodes.
Duplications above the species root require `--max-age`. Contradictory
calibrations and time ordering are rejected rather than silently relaxed.

## Inference and uncertainty

Without an alignment, the native model treats input branch lengths as exact
observations and marginalizes Gaussian log rates. This conditions on the root
split and does not account for sequence-sampling error. Rates are independent
by default; `--rate-correlation` selects correlation per gene-tree edge.

Add `--alignment family.fasta` for sequence inference. DNA defaults to GTR and
protein to LG, with four gamma categories. Automatic inference uses a validated
quadratic likelihood with marginalized rates when available; otherwise it can
use exact conditional joint MAP, with the choice recorded in diagnostics.
`--inference marginal` forbids fallback; `--likelihood exact` selects the exact
conditional joint-MAP route.

`--uncertainty none` is the default. Options include `laplace`, `profile`,
`bootstrap`, and `input-ensemble`. Their intervals have different interpretations;
inspect `interval_status` and the manifest. Bootstrap requires at least 20
replicates. Input ensembles require paired sample ordering when both gene and
species tree collections are supplied; they do not automatically combine
within-fit uncertainty into a posterior.

`--rate-sd` fixes log-rate SD. Zero specifies a strict clock for sequence
inference. In tree-only mode, zero is rejected if the input branches cannot
satisfy a strict clock under the chronology constraints. Rate-bootstrap
intervals are unavailable at the strict-clock limit.

## Outputs and reuse

An output prefix creates `.dated.nwk`, `.nodes.tsv`, `.species.tsv`, `.events.tsv`,
`.shared-ages.tsv`, `.age-samples.tsv`, `.likelihood.json`, `.mcmctree-trace.tsv`,
and `.manifest.json`. Optional sample and trace tables may be empty. The manifest
records the estimator, diagnostics, options, and input/output hashes. Files are
published together through a transaction.

Use `--likelihood-summary family.likelihood.json` to reuse an available quadratic
summary for the same rooted topology and tip labels. Joint-MAP variance
estimation uses the summary's unclocked non-root lengths, not the new input
Newick lengths. Without the original alignment, only a local trust-region
check is possible; exact approximation validation and site bootstrap are unavailable.

## Optional MCMCTree reference

`--backend mcmctree --alignment family.fasta --substitution-model hky` runs an
installed MCMCTree executable directly. `--mcmctree-bin` selects its path.
JC69 and HKY are supported. Approximate MCMCTree likelihood additionally needs
BASEML. PAML uses soft calibration priors, unlike the native hard bounds;
the output records the distinction and any unselected duplication constraints.

Separate chains, retained control files, split R-hat, and ESS support checking
the reference run. A short successful run does not establish convergence.
Run `nwkit radte --help` for all controls.

## Workflow benchmarks

See [RADTE workflow performance](https://github.com/kfuku52/nwkit/wiki/RADTE-performance) for pinned-version native, R RADTE and MCMCTree comparisons, including runtime, accuracy, interval coverage, limitations and reproducible data.


## Optional IQ-TREE 3 library worker

NWKIT 0.43.15 and later can use an external worker linked to an
unmodified official IQ-TREE 3 library. IQ-TREE is not bundled in NWKIT, and
analysis runs never download or compile it. The ordinary IQ-TREE 3 CLI remains
required for the initial model fit.

See [IQ-TREE library setup](IQ-TREE-library) for the library build, one-time
adapter installation, availability checks, runtime selection and separate
Conda packaging. The optional library interface requires NWKIT 0.43.15 or later with
`python -m nwkit.iqtree_library --help`; it is not present in older releases.

## References

These references provide reconciliation, dating, and sequence-model background. They do not establish accuracy or interval coverage for the experimental native RADTE estimator.

- Page, R.D.M. (1994). [Maps Between Trees and Cladistic Analysis of Historical Associations among Genes, Organisms, and Areas](https://doi.org/10.1093/sysbio/43.1.58). *Systematic Biology* 43:58–77. Methodological background for mapping gene trees to species trees.
- Yang, Z.; Rannala, B. (2006). [Bayesian Estimation of Species Divergence Times Under a Molecular Clock Using Multiple Fossil Calibrations with Soft Bounds](https://doi.org/10.1093/molbev/msj024). *Molecular Biology and Evolution* 23:212–226. Dating background and the optional MCMCtree reference backend.
- dos Reis, M.; Yang, Z. (2011). [Approximate Likelihood Calculation on a Phylogeny for Bayesian Estimation of Divergence Times](https://doi.org/10.1093/molbev/msr045). *Molecular Biology and Evolution* 28:2161–2172. Approximate likelihood dating background; NWKIT’s native estimator and intervals are distinct.
- Le, S.Q.; Gascuel, O. (2008). [An Improved General Amino Acid Replacement Matrix](https://doi.org/10.1093/molbev/msn067). *Molecular Biology and Evolution* 25:1307–1320. Substitution model: LG amino-acid replacement rates.
- Minh, B.Q. et al. (2020). [IQ-TREE 2: New Models and Efficient Methods for Phylogenetic Inference in the Genomic Era](https://doi.org/10.1093/molbev/msaa015). *Molecular Biology and Evolution* 37:1530–1534. Software background for the optional IQ-TREE sequence engine.
