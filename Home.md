## Overview

NWKIT is a command-line toolkit for tree processing and visualization,
phylogeny-aware trait analysis, and gene-family evolution. Reconciliation-aware
contrasts, regression, and experimental dating account for paralogs mapped to
the same species event. Native MUL-tree D+L parsimony, experimental gene-count
and gene-topology likelihoods, and focal-lineage Ks correction address distinct
questions; none alone establishes a whole-genome duplication.

This wiki documents the current default-branch source. Packaged releases may
lag behind it, so run `nwkit --version` when checking whether an installed
copy includes a recently documented workflow.

## Quick start

```bash
nwkit --version
nwkit info --infile tree.nwk
nwkit draw --infile tree.nwk --outfile tree.svg
```

Use `nwkit --help` to list subcommands and `nwkit SUBCOMMAND --help` for the
authoritative options of one command.

## Setting up

- [Installation and dependencies](https://github.com/kfuku52/nwkit/wiki/Installation-and-dependencies)

## Concepts and workflows

- [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions): Canonical option names, standard streams, shared table contracts, and output vocabulary
- [Development and validation](https://github.com/kfuku52/nwkit/wiki/Development-and-validation): Formatting, tests, complexity warnings, and documented upper-limit exceptions
- [Provenance audit records](https://github.com/kfuku52/nwkit/wiki/Provenance-audit-records): Appending machine-readable arguments, hashes, warnings, and execution status to JSON Lines
- [RADTE workflow benchmarks](https://github.com/kfuku52/nwkit/wiki/RADTE-performance): Runtime, accuracy, interval coverage and reproducible data for pinned versions
- [Reconciled gene-tree dating](https://github.com/kfuku52/nwkit/wiki/nwkit-radte): Shared speciation ages, native relaxed clocks, and an optional MCMCTree reference
- [Reconciled phylogenetic regression](https://github.com/kfuku52/nwkit/wiki/nwkit-regress#reconciled-speciation-contrast-mode): Relating gene-expression changes to species-trait changes without treating repeated paralogs as independent species events
- [Tree matching and projected matches](https://github.com/kfuku52/nwkit/wiki/Tree-matching-and-projected-matches): Exact and shared-tip correspondence, ambiguity handling, and transfer safety
- [VertLife reference trees](https://github.com/kfuku52/nwkit/blob/master/docs/guides/VERTLIFE.md) for dated constraints, rooting, and reference-age reports

## Subcommands

- [`annotate`](https://github.com/kfuku52/nwkit/wiki/nwkit-annotate): Attaching tip-table values and aggregating them as Newick properties
- [`asr`](https://github.com/kfuku52/nwkit/blob/master/docs/guides/ASR.md): Inferring Mk/covarion/mixture/threshold or scalar/multivariate Gaussian ancestral traits, with regimes, joint evolutionary/individual covariance, model comparison, simulation diagnostics, and automatic trait-type detection; supports [branch-specific BM/OU and fixed Gaussian jumps](https://github.com/kfuku52/nwkit/blob/master/docs/guides/BRANCH_GAUSSIAN.md)
- [`asrcompare`](https://github.com/kfuku52/nwkit/wiki/nwkit-asrcompare): Batch-fitting applicable ASR models and comparing compatible likelihood/root groups with AIC, AICc, BIC, and an optional PDF
- [`check-constraint`](https://github.com/kfuku52/nwkit/wiki/nwkit-check-constraint): Verifying retention of alignment tips and required topological splits
- [`cladefreq`](https://github.com/kfuku52/nwkit/wiki/nwkit-cladefreq): Summarizing clade frequencies across a tree collection
- [`collapse`](https://github.com/kfuku52/nwkit/wiki/nwkit-collapse): Collapsing internal branches by support and/or branch length
- [`compose`](https://github.com/kfuku52/nwkit/wiki/nwkit-compose): Assembling compatible roots, values, and annotations from multiple trees
- [`consensus`](https://github.com/kfuku52/nwkit/wiki/nwkit-consensus): Generating a consensus tree or transferring consensus support to a reference tree
- [`constrain`](https://github.com/kfuku52/nwkit/wiki/nwkit-constrain): Generating a species-tree-like Newick file for topological constraint
- [`contrast`](https://github.com/kfuku52/nwkit/wiki/nwkit-contrast): Calculating continuous-trait phylogenetic independent contrasts, with biological/technical replicates, batch adjustment, propagated sampling covariance, and reconciled gene-tree event mappings
- [`convert`](https://github.com/kfuku52/nwkit/wiki/nwkit-convert): Converting Newick, NHX, FigTree and MCMCtree output with explicit time scaling and interval retention
- [`diff`](https://github.com/kfuku52/nwkit/wiki/nwkit-diff): Reporting interpretable clade, root, value, and annotation differences between trees
- [`dist`](https://github.com/kfuku52/nwkit/wiki/nwkit-dist): Comparing tree topology and branch lengths with multiple distance metrics
- [`draw`](https://github.com/kfuku52/nwkit/wiki/nwkit-draw): Drawing phylogenetic trees with Cartesian, polar, unrooted, spiral, or fractal geometry, annotation-aware spacing, and auditable layout reports
- [`drop`](https://github.com/kfuku52/nwkit/wiki/nwkit-drop): Removing node and branch information
- [`dtt`](https://github.com/kfuku52/nwkit/wiki/nwkit-dtt): Continuous-trait disparity through time with a Brownian null envelope, MDI and figures
- [`gene-tree-search`](https://github.com/kfuku52/nwkit/wiki/nwkit-gene-tree-search): Detecting coupled tip sets, proposing complete-tip regrafts and comparing independent GeneRax joint fits with explicit search limits
- [`image`](https://github.com/kfuku52/nwkit/wiki/nwkit-image): Retrieving representative species images with license-aware filtering
- [`info`](https://github.com/kfuku52/nwkit/wiki/nwkit-info): Printing tree information
- [`intersection`](https://github.com/kfuku52/nwkit/wiki/nwkit-intersection): Dropping non-overlapping leaves/sequences between two trees or between a tree and an alignment
- [`ksrate`](https://github.com/kfuku52/nwkit/wiki/nwkit-ksrate): Focal-lineage Ks correction with multiple outgroups, shared-family bootstrap and inconsistency diagnostics
- [`label`](https://github.com/kfuku52/nwkit/wiki/nwkit-label): Adding unique node labels
- [`mark`](https://github.com/kfuku52/nwkit/wiki/nwkit-mark): Adding texts to node labels by identifying the targets with a leaf name regex
- [`mcmctree-run`](https://github.com/kfuku52/nwkit/wiki/nwkit-mcmctree-run): Running four independent PAML chains with diagnostic-guided sampling and restartable checkpoints
- [`mcmctree-tree`](https://github.com/kfuku52/nwkit/wiki/nwkit-mcmctree-tree): Preparing PAML calibrations and converting posterior node ages into dated NHX trees
- [`monophyly`](https://github.com/kfuku52/nwkit/wiki/nwkit-monophyly): Assessing whether species or trait-defined groups are monophyletic
- [`mul-reconcile`](https://github.com/kfuku52/nwkit/wiki/nwkit-mul-reconcile): Exact GRAMPA-style MUL-tree D+L parsimony with repeated-subtree reuse and auditable node mappings, conditional MSC fitting and experimental locus DL + ILS comparison
- [`nhx2nwk`](https://github.com/kfuku52/nwkit/wiki/nwkit-nhx2nwk): Writing plain Newick from an NHX tree
- [`nwk2table`](https://github.com/kfuku52/nwkit/wiki/nwkit-nwk2table): Converting a Newick tree into a parent-child table
- [`pca`](https://github.com/kfuku52/nwkit/wiki/nwkit-pca): Phylogenetic PCA with BM or shared lambda, evolutionary loadings, ancestral PC intervals and phylomorphospace figures
- [`printlabel`](https://github.com/kfuku52/nwkit/wiki/nwkit-printlabel): Searching and printing node labels
- [`prune`](https://github.com/kfuku52/nwkit/wiki/nwkit-prune): Pruning leaves
- [`radte`](https://github.com/kfuku52/nwkit/wiki/nwkit-radte): Experimental reconciled gene-tree dating with shared speciation ages, native relaxed clocks, and an optional MCMCTree reference backend
- [`radte-compare`](https://github.com/kfuku52/nwkit/wiki/nwkit-radte-compare): Comparing fixed, bounded, and sampled species-age analyses for one gene family
- [`reconcile`](https://github.com/kfuku52/nwkit/wiki/nwkit-reconcile): Mapping rooted gene-tree nodes and events onto a rooted species tree, with [LCA loss counts](https://github.com/kfuku52/nwkit/blob/master/docs/guides/RECONCILIATION_EXPORTS.md)
- [`regress`](https://github.com/kfuku52/nwkit/wiki/nwkit-regress): Fitting conventional or reconciled Gaussian/multivariate PGLS and categorical, count, zero-inflated, positive, proportion, or censored phylogenetic GLMMs, with partial responses, biological replicates, gene-tree ensembles, latent-predictor measurement error, and automatic shape-parameter estimation
- [`regress-select`](https://github.com/kfuku52/nwkit/wiki/nwkit-regress-select): Exploratory phylogenetic lasso/elastic net with nested group cross-validation and selection frequencies, without post-selection P-values
- [`rename`](https://github.com/kfuku52/nwkit/wiki/nwkit-rename): Renaming nodes using a TSV mapping or regular expression
- [`rescale`](https://github.com/kfuku52/nwkit/wiki/nwkit-rescale): Rescale branch length with a given factor
- [`root`](https://github.com/kfuku52/nwkit/wiki/nwkit-root): Placing, transferring, or reconciliation-rooting the tree root, with [all optimal roots export](https://github.com/kfuku52/nwkit/blob/master/docs/guides/RECONCILIATION_EXPORTS.md)
- [`rootcompare`](https://github.com/kfuku52/nwkit/wiki/nwkit-rootcompare): Comparing rooting methods in a TSV summary and a branch-marked PDF
- [`sample`](https://github.com/kfuku52/nwkit/wiki/nwkit-sample): Selecting a representative leaf subset by filters, ranks, and sampling method
- [`sanitize`](https://github.com/kfuku52/nwkit/wiki/nwkit-sanitize): Eliminating non-standard Newick flavors
- [`shift`](https://github.com/kfuku52/nwkit/blob/master/docs/guides/SHIFT.md): Experimental OU shift selection, [native multivariate inference](https://github.com/kfuku52/nwkit/blob/master/docs/guides/NATIVE_SHIFT.md), [evolutionary covariance and simulation](https://github.com/kfuku52/nwkit/blob/master/docs/guides/SHIFT_COVARIANCE.md), and an optional legacy kfl1ou backend
- [`shift-simulate`](https://github.com/kfuku52/nwkit/wiki/nwkit-shift-simulate): Generating correlated OU shift datasets and known truth from explicit parameters or native model fits
- [`shuffle`](https://github.com/kfuku52/nwkit/wiki/nwkit-shuffle): Shuffling branches and/or labels
- [`signal`](https://github.com/kfuku52/nwkit/wiki/nwkit-signal): Estimating and testing continuous-trait phylogenetic signal with K, lambda, known sampling errors, profile intervals, and per-method BH correction
- [`skim`](https://github.com/kfuku52/nwkit/wiki/nwkit-skim): Sampling leaves from clades with shared traits
- [`subtree`](https://github.com/kfuku52/nwkit/wiki/nwkit-subtree): Generating a subtree Newick file
- [`table2nwk`](https://github.com/kfuku52/nwkit/wiki/nwkit-table2nwk): Converting a parent-child table into a Newick tree
- [`transfer`](https://github.com/kfuku52/nwkit/wiki/nwkit-transfer): Transferring information between trees
- [`validate`](https://github.com/kfuku52/nwkit/wiki/nwkit-validate): Validating one or more Newick trees and reporting structural issues
- [`wgd-count`](https://github.com/kfuku52/nwkit/wiki/nwkit-wgd-count): Experimental native DL/WGM gene-count candidates, model adequacy and branch-burst diagnostics, fixed-event sensitivity, and resumable search-wide bootstrap
- [`wgd-tree`](https://github.com/kfuku52/nwkit/wiki/nwkit-wgd-tree): Fixed-topology DL/WGD likelihood and conditional node assignments, with optional fixed background doublings
