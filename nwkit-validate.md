## Overview

`nwkit validate` checks one or more Newick trees and writes a tab-separated report.

It can summarize structural issues such as duplicated leaf labels, empty labels, negative branch lengths, missing support values, non-binary topology, format ambiguity, and inconsistent leaf sets across a tree collection.

## Basic example

### Command
```
nwkit validate -i trees.nwk -o validate.tsv
```

The input may contain multiple Newick trees in one file.

### Example input (`trees.nwk`)
```text
((A:-1,A:1):1,B:1);
((A:1,B:1):1,(C:1,E:1):1);
```

### Example output excerpt (`validate.tsv`)

| tree_id | status | num_duplicate_leaf_names | num_negative_branch_nodes | leaf_set_matches_first | issues |
| --- | --- | --- | --- | --- | --- |
| 1 | invalid | 1 | 1 | True | duplicate_leaf_names,negative_branch_length |
| 2 | invalid | 0 | 0 | False | leaf_set_mismatch |

The actual report also includes parser information, support counts, rooted/ultrametric flags, and other structural summary columns.

## Requiring rooted, ultrametric, binary trees

### Command
```
nwkit validate -i trees.nwk -o validate.tsv \
  --require-rooted yes \
  --require-ultrametric yes \
  --require-binary yes
```

## Checking support and parser-related issues

### Command
```
nwkit validate -i trees.nwk -o validate.tsv \
  --require-all-support yes \
  --require-unambiguous-format yes \
  --require-unquoted-names yes
```

## Species-aware validation

### Command
```
nwkit validate -i trees.nwk -o validate.tsv \
  --check-species yes
```

This checks whether tip labels can be parsed as species labels and whether repeated species labels are monophyletic.

## Other options

- `--require-same-leaf-set yes|no`: for multiple trees, require all trees to share the same leaf set
- `--require-same-rooting yes|no`: for multiple trees, require the same rooted/unrooted status and, when rooted, the same root bipartition
- `--fail-on-issue yes|no`: write the complete report and then exit nonzero when any issue is reported

`--format auto-strict` is useful when ambiguous unquoted numeric internal labels should fail during parsing rather than be resolved automatically.

## Requiring complete branch lengths

```sh
nwkit validate --infile dated.nhx --require-all-lengths yes --fail-on-issue yes --outfile validation.tsv
```

From NWKIT 0.43.7, `--require-all-lengths yes` reports `missing_branch_length`
when any non-root node lacks a branch length. The root stem remains optional.
The default is `no`; TSV columns are unchanged. Finite and non-negative lengths
are always checked. This requirement is separate from ultrametricity, so rounded
posterior mean branch lengths need not be exactly ultrametric.

Use [`convert`](https://github.com/kfuku52/nwkit/wiki/nwkit-convert) to extract and
serialize a selected tree from FigTree NEXUS or MCMCtree output.

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for tree parsing and structural inspection. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
