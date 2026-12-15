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

The sequence examples below use [NWKIT 0.50.0](https://github.com/kfuku52/nwkit/releases/tag/v0.50.0).
Check your installed version with `nwkit --version`. Jump to the
[model examples](#choosing-a-sequence-model) or the [duplication age comparison](#how-accurately-did-the-models-date-duplications).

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

## Choosing a sequence model

With NWKIT 0.50.0 or later, use `-m` or `--model` for the complete model.
`+R4` estimates four relative site rates and their weights. A bare model
such as `-m GTR` uses one rate. Omitting `-m` keeps automatic selection
with four gamma categories. Older native model flags still work with a
deprecation warning. Use one interface per run.

| Model | Input | What counts as one site |
| --- | --- | --- |
| `GTR+R4` | Aligned DNA | One nucleotide |
| `GY+F3X4+R4` | In-frame coding DNA, standard genetic code | One codon, with base frequencies estimated by codon position |
| `LG+R4` | Aligned protein | One amino acid |

Use a gene tree with branch lengths in the units of the selected model.
The native GY implementation measures expected nucleotide changes per
codon. LG uses amino acid replacements per residue. Compare the **ages**
on the shared species timescale. Raw branch rates and likelihood values
across these representations have different meanings.

To try all three fits, unpack the [study archive](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-r4-050/radte-r4-1.0.0.zip)
and run the following from its `example` directory. The three gene trees
have the same topology. Each command writes its own output files.

```sh
fit_radte() {
  nwkit radte --species-tree species.nwk --species-map-tsv map.tsv \
    --gene-tree "$1.nwk" --reconcile lca --alignment "$2" -m "$3" \
    --likelihood exact --inference joint-map --uncertainty none \
    --max-age 1000 --maxiter 1000 --starts 3 --seed 1 \
    --sequence-threads 8 --out-prefix "results/$1"
}
fit_radte gtr alignment.fa 'GTR+R4'
fit_radte gy  alignment.fa 'GY+F3X4+R4'
fit_radte lg  protein.fa   'LG+R4'
```

## How accurately did the models date duplications?

**GTR+R4 had the lowest mean absolute error on the codon simulations, with a small advantage over GY.** Across the 192 families generated under GY or ECMK07, GY's error exceeded GTR's by 0.21 time units (paired 95% interval 0.05 to 0.39). LG's excess error was 2.62 units (2.12 to 3.16). The gap between LG and GTR was largest at the lower amount of sequence change.

For short coding alignments like these, GTR+R4 is a reasonable first fit. GY retains explicit codon structure. Including the masked nucleotide controls reduced the GY–GTR difference to 0.07 units (−0.08 to 0.23), so the experiment does not establish a general winner. The LG result applies to translations of these short alignments. It cannot establish how well LG dates other protein families.

The experiment used [NWKIT 0.50.0](https://github.com/kfuku52/nwkit/tree/2d4e02f1bd60ef23d7cbcef361caff1d7cd650e5)
on **288 simulated families**. Each had 32 gene tips from 16 species and
12 duplications, four on internal branches and eight on terminal branches.
We supplied the true rooted topology and species times, then ran LCA
reconciliation. Only the unknown duplication ages contribute to the error.

Each species branch spans 100 time units. A mean absolute error (MAE)
of 8 means that the estimate missed the true age by 8 time units on
average. It represents 8% of the branch duration, regardless of how old
the duplication was.

| Generating conditions | Matched families | GTR+R4 MAE | GY+F3X4+R4 MAE | LG+R4 MAE |
| --- | ---: | ---: | ---: | ---: |
| GY | 96 | 8.54 | 8.74 | 11.40 |
| ECMK07 | 96 | 8.99 | 9.22 | 11.37 |
| **Four codon conditions** | 192 | 8.77 | 8.98 | 11.39 |
| Masked GTR controls | 96 | 8.23 | 8.01 | 9.86 |
| All six conditions | 288 | 8.59 | 8.66 | 10.88 |

Each row gives equal weight to its constituent conditions. The four codon conditions combine the first two rows.

![Mean absolute age errors and paired differences from GTR for six simulation conditions](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/radte-r4-050/comparison.png)

The dots and squares compare GY and LG with GTR on the same families.
A value to the right of zero means a larger error than GTR. Lines show
pointwise 95% intervals from 50,000 bootstrap draws. Each draw resampled
whole families within each condition, keeping the three fits and all
12 events together. The intervals describe uncertainty in the **difference
in average error**. Individual age intervals and their coverage were
outside this experiment.

### Reading the simulation

- **Coding sequences.** GY and ECMK07 each generated 128 codons per
  sequence. GTR and GY received the same 384 nucleotides. LG received
  the 128-residue translation, which loses synonymous differences.
  This compares three ways of analyzing a coding alignment. There was
  no LG-generated protein condition.
- **Nucleotide controls.** GTR generated independent nucleotide sites.
  At each tip, stop triplets were masked as `NNN` for GTR and GY and
  `X` for LG. These controls are separate because the masking depends
  on the observed sequence.
- **Amount of change.** Each generator had 48 families at each of two
  settings, 0.23 and 0.90 expected nucleotide changes per triplet over
  100 time units. Site rates were 0.15, 0.60, 1.05 and 2.20 with equal
  probabilities. Branch multipliers were independent lognormal draws
  with mean 1 and log standard deviation 0.2.
- **Fitting.** All models estimated branch lengths and FreeRate parameters.
  Starting lengths were constant within a tree. No simulated gene branch
  length or duplication age entered a fit. The native estimator used exact
  likelihood and conditional joint MAP, with three starts. The comparison
  used one sequence thread per fit and ran families in parallel.

All 864 fits finished, giving three estimates for each of 3,456 duplications. We checked the tip sets of the dated clades, translated alignments, time constraints and output hashes. Fits with multiple local optima or dates near a bound stayed in the analysis.

Absolute error and directional bias answer different questions. In the codon simulations, GTR overestimated ages by 1.46 units on average, compared with 0.52 for GY and 0.04 for LG. LG had the largest absolute error even though its positive and negative errors nearly canceled. The study holds topology and species ages fixed and uses one alignment length. Errors in those inputs could change the ranking.

### When three estimates agree

In the first low-change GY family, the duplication ancestral to A0 and B0
occurred at age 146.8. All three models placed it near the upper bound
of 200. These estimates remain in the error summaries. When a date is
important, compare `estimated_age` with `age_min` and `age_max` in
`.nodes.tsv` and inspect `diagnostics` in the manifest.

![Eight-tip subtree with three true duplication ages and the estimates from each model](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/radte-r4-050/example.png)

### Time for one example family

The machine was busy with other work. Its one-minute load average ranged from 235 to 276 at the start of the measured runs. These times can be sensitive to contention. Use the input files above to measure performance on your own system.

| Model | Median wall time | Wall time range | Median CPU time | Peak RSS |
| --- | ---: | ---: | ---: | ---: |
| GTR+R4 | 24.38 s | 24.23–26.43 s | 16.32 s | 169 MiB |
| GY+F3X4+R4 | 52.94 s | 48.23–54.36 s | 70.86 s | 628 MiB |
| LG+R4 | 5.84 s | 5.21–5.97 s | 4.39 s | 214 MiB |

We ran the same fits one at a time on an Apple M2 Max with eight sequence threads.
Each timing includes a fresh CLI process, input parsing, reconciliation,
model fitting, age estimation and output writing. We excluded one warmup
per model and rotated the order over three measured runs. Timings exclude
interval estimation and plotting. CPU time sums user and system time across
threads. Peak RSS is the largest resident memory measurement from the three runs.

[Study protocol](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-r4-050/README.md) · [Error summaries](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-r4-050/summary.csv) · [Paired differences](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-r4-050/paired.csv) · [Completion and diagnostics](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-r4-050/diagnostics.csv) · [Timings](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-r4-050/timing.csv) · [Inputs, scripts and per-family results](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-r4-050/radte-r4-1.0.0.zip) · [SHA-256](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-r4-050/SHA256SUMS)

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
`.shared-ages.tsv`, `.age-samples.tsv`, `.conditional-intervals.tsv`,
`.uncertainty-components.tsv`, `.likelihood.json`, `.mcmctree-trace.tsv`,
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
