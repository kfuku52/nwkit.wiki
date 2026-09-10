## Overview

NWKIT is a command-line toolkit for inspecting, transforming, comparing, and
drawing Newick trees. Experimental reconciled gene-tree dating shares ages
across paralogs mapped to the same species event. NWKIT also provides reconciliation-aware contrasts and
phylogenetic regression for analyses in which duplicated gene lineages must
not be treated as independent repetitions of one species event.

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
- [Tree matching and projected matches](https://github.com/kfuku52/nwkit/wiki/Tree-matching-and-projected-matches): Exact and shared-tip correspondence, ambiguity handling, and transfer safety
- [Provenance audit records](https://github.com/kfuku52/nwkit/wiki/Provenance-audit-records): Appending machine-readable arguments, hashes, warnings, and execution status to JSON Lines
- [Reconciled phylogenetic regression](https://github.com/kfuku52/nwkit/wiki/nwkit-regress#reconciled-speciation-contrast-mode): Relating gene-expression changes to species-trait changes without treating repeated paralogs as independent species events

- [Reconciled gene-tree dating](https://github.com/kfuku52/nwkit/wiki/nwkit-radte): Shared speciation ages, native relaxed clocks, and an optional MCMCTree reference
- [RADTE workflow benchmarks](https://github.com/kfuku52/nwkit/wiki/RADTE-performance): Runtime, accuracy, interval coverage and reproducible data for pinned versions
- [Development and validation](https://github.com/kfuku52/nwkit/wiki/Development-and-validation): Formatting, tests, complexity warnings, and documented upper-limit exceptions

## Subcommands

- [`annotate`](https://github.com/kfuku52/nwkit/wiki/nwkit-annotate): Joining tabular tip data to a tree and aggregating values onto internal nodes
- [`asr`](https://github.com/kfuku52/nwkit/wiki/nwkit-asr): Inferring categorical ancestral states and imputing missing tip states under an Mk model
- [`cladefreq`](https://github.com/kfuku52/nwkit/wiki/nwkit-cladefreq): Summarizing clade frequencies across a tree collection
- [`collapse`](https://github.com/kfuku52/nwkit/wiki/nwkit-collapse): Collapsing internal branches by support and/or branch length
- [`compose`](https://github.com/kfuku52/nwkit/wiki/nwkit-compose): Building one tree from topology, root, labels, support, lengths, and properties supplied by related trees
- [`consensus`](https://github.com/kfuku52/nwkit/wiki/nwkit-consensus): Generating a consensus tree or transferring consensus support to a reference tree
- [`constrain`](https://github.com/kfuku52/nwkit/wiki/nwkit-constrain): Generating a species-tree-like Newick file for topological constraint
- [`contrast`](https://github.com/kfuku52/nwkit/wiki/nwkit-contrast): Computing ordinary or reconciliation-aware phylogenetic independent contrasts and propagating replicate uncertainty
- [`convert`](https://github.com/kfuku52/nwkit/wiki/nwkit-convert): Converting Newick, NHX, FigTree and MCMCtree output with explicit time scaling and interval retention
- [`diff`](https://github.com/kfuku52/nwkit/wiki/nwkit-diff): Reporting leaf-set, rooting, clade or split, value, and property differences between trees
- [`dist`](https://github.com/kfuku52/nwkit/wiki/nwkit-dist): Comparing tree topology and branch lengths with multiple distance metrics
- [`draw`](https://github.com/kfuku52/nwkit/wiki/nwkit-draw): Drawing a phylogenetic tree with optional speciation/duplication node markers
- [`drop`](https://github.com/kfuku52/nwkit/wiki/nwkit-drop): Removing node and branch information
- [`image`](https://github.com/kfuku52/nwkit/wiki/nwkit-image): Retrieving representative species images with license-aware filtering
- [`info`](https://github.com/kfuku52/nwkit/wiki/nwkit-info): Printing tree information
- [`intersection`](https://github.com/kfuku52/nwkit/wiki/nwkit-intersection): Dropping non-overlapping leaves/sequences between two trees or between a tree and an alignment
- [`label`](https://github.com/kfuku52/nwkit/wiki/nwkit-label): Adding unique node labels
- [`mark`](https://github.com/kfuku52/nwkit/wiki/nwkit-mark): Adding text to node labels by identifying targets with a leaf-name regex
- [`mcmctree`](https://github.com/kfuku52/nwkit/wiki/nwkit-mcmctree): Preparing PAML calibrations and summarizing posterior node ages as dated NHX trees
- [`monophyly`](https://github.com/kfuku52/nwkit/wiki/nwkit-monophyly): Assessing whether species or trait-defined groups are monophyletic
- [`nwk2table`](https://github.com/kfuku52/nwkit/wiki/nwkit-nwk2table): Converting a Newick tree into a parent-child table
- [`regress`](https://github.com/kfuku52/nwkit/wiki/nwkit-regress): Fitting conventional PGLS, reconciled speciation-contrast models, and supported phylogenetic GLMMs
- [`printlabel`](https://github.com/kfuku52/nwkit/wiki/nwkit-printlabel): Searching and printing node labels
- [`prune`](https://github.com/kfuku52/nwkit/wiki/nwkit-prune): Pruning leaves
- [`rename`](https://github.com/kfuku52/nwkit/wiki/nwkit-rename): Renaming nodes using a TSV mapping or regular expression
- [`reconcile`](https://github.com/kfuku52/nwkit/wiki/nwkit-reconcile): Mapping rooted gene-tree events and lineages onto a rooted species tree
- [`radte`](https://github.com/kfuku52/nwkit/wiki/nwkit-radte): Experimental reconciled gene-tree dating with shared speciation ages
- [`rescale`](https://github.com/kfuku52/nwkit/wiki/nwkit-rescale): Rescaling branch lengths by a given factor
- [`root`](https://github.com/kfuku52/nwkit/wiki/nwkit-root): Placing or transferring the tree root
- [`rootcompare`](https://github.com/kfuku52/nwkit/wiki/nwkit-rootcompare): Comparing applicable rooting methods in a TSV summary and branch-marked PDF
- [`sample`](https://github.com/kfuku52/nwkit/wiki/nwkit-sample): Selecting a representative leaf subset by filters, ranks, and sampling method
- [`sanitize`](https://github.com/kfuku52/nwkit/wiki/nwkit-sanitize): Eliminating non-standard Newick flavors
- [`shift`](https://github.com/kfuku52/nwkit/wiki/nwkit-shift): Development OU optimum-shift inference and methodological references (not yet in the public default branch as of 10 September 2026)
- [`shuffle`](https://github.com/kfuku52/nwkit/wiki/nwkit-shuffle): Shuffling branches and/or labels
- [`skim`](https://github.com/kfuku52/nwkit/wiki/nwkit-skim): Sampling leaves from clades with shared traits
- [`subtree`](https://github.com/kfuku52/nwkit/wiki/nwkit-subtree): Generating a subtree Newick file
- [`table2nwk`](https://github.com/kfuku52/nwkit/wiki/nwkit-table2nwk): Converting a parent-child table into a Newick tree
- [`transfer`](https://github.com/kfuku52/nwkit/wiki/nwkit-transfer): Transferring information between trees
- [`validate`](https://github.com/kfuku52/nwkit/wiki/nwkit-validate): Validating one or more Newick trees and reporting structural issues
