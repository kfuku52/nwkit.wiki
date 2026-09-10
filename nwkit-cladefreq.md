## Overview

`nwkit cladefreq` summarizes how often each internal clade appears in a collection of rooted trees.

The output is a tab-separated table with the clade leaf set, clade size, weighted count, and frequency.

![Three rooted phylogenetic trees are summarized into clade frequencies, which also determine the support values and retained clades of a consensus tree.](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/tree-collection-consensus-cladefreq.svg)

*Figure 1. From a tree collection to clade frequencies and consensus support. Clades `{A,B}` and `{C,D}` occur in two of three trees, whereas `{A,C}` and `{B,D}` occur once. `nwkit cladefreq` reports all four frequencies; the default `nwkit consensus` analysis retains the compatible clades above `--min-freq 0.5` and writes their 66.7% frequencies as support.*

## Basic example

### Command
```
nwkit cladefreq -i trees.nwk -o cladefreq.tsv
```

The input may contain multiple Newick trees in one file, one after another.

### Example input (`trees.nwk`)
```text
((A:1,B:1):1,(C:1,D:1):1);
((A:1,B:1):1,(C:1,D:1):1);
((A:1,C:1):1,(B:1,D:1):1);
```

### Example output (`cladefreq.tsv`)

| descendant_taxa | num_taxa | weight_sum | frequency |
| --- | --- | --- | --- |
| A,B | 2 | 2.0 | 66.66666666666666 |
| C,D | 2 | 2.0 | 66.66666666666666 |
| A,C | 2 | 1.0 | 33.33333333333333 |
| B,D | 2 | 1.0 | 33.33333333333333 |

## Weighted frequencies

### Command
```
nwkit cladefreq -i trees.nwk -o cladefreq.tsv \
  --weight-tsv weights.tsv
```

The weight table must contain a `weight` column and may optionally contain a 1-based `tree_id` column.

## Comparing to a reference topology

### Command
```
nwkit cladefreq -i trees.nwk -o cladefreq.tsv \
  --reference reference.nwk
```

When a reference tree is provided, `in_reference` and `reference_support` columns are added to the output.

## Other options

- `--support-scale percent|proportion`: report clade frequencies as percentages or proportions
- `--threads INT`: parse and summarize input trees with the requested number of workers

`descendant_taxa` is a deterministic, comma-separated taxon set. See [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions) for the shared output vocabulary.

## References

- Margush, T.; McMorris, F.R. (1981). [Consensus n-trees](https://doi.org/10.1007/bf02459446). *Bulletin of Mathematical Biology* 43:239–244. Method background: consensus from recurring clades.
- Felsenstein, J. (1985). [Confidence Limits on Phylogenies: An Approach Using the Bootstrap](https://doi.org/10.2307/2408678). *Evolution* 39:783–791. Interpretation: clade frequencies represent bootstrap support when the input trees are bootstrap replicates; arbitrary tree collections are not automatically bootstrap samples.
