## Overview

`nwkit consensus` builds a consensus tree from a collection of rooted trees or transfers consensus support values onto a reference tree.

A newly built consensus is normalized so that singleton internal nodes are not emitted. In particular, a one-tip consensus is written as a direct leaf. `--reference` mode is different: it deliberately keeps the supplied reference topology unchanged while annotating it.

![Three rooted phylogenetic trees are summarized into clade frequencies, which also determine the support values and retained clades of a consensus tree.](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/tree-collection-consensus-cladefreq.svg)

*Figure 1. Building a supported consensus from repeated clades. Clades `{A,B}` and `{C,D}` occur in two of three input trees and exceed the default `--min-freq 0.5`; the conflicting `{A,C}` and `{B,D}` clades occur once and are excluded. The retained clade frequencies become branch support values in the consensus tree.*

## Basic example

### Command
```
nwkit consensus -i trees.nwk -o consensus.nwk
```

By default, `nwkit consensus` uses the greedy consensus rule with `--min-freq 0.5`.

### Example input (`trees.nwk`)
```text
((A:1,B:1):1,(C:1,D:1):1);
((A:1,B:1):1,(C:1,D:1):1);
((A:1,C:1):1,(B:1,D:1):1);
```

### Example output (`consensus.nwk`)
```text
((A,B)66.6667,(C,D)66.6667);
```

## Strict and majority consensus

### Command
```
nwkit consensus -i trees.nwk -o consensus.nwk \
  --method strict
```

### Command
```
nwkit consensus -i trees.nwk -o consensus.nwk \
  --method majority
```

- `strict`: keep only clades present in all trees
- `majority`: keep clades with frequency greater than `0.5`
- `greedy`: keep compatible clades above `--min-freq`

## Branch lengths in the consensus tree

### Command
```
nwkit consensus -i trees.nwk -o consensus.nwk \
  --branch-length mean
```

Use `mean` or `median` to aggregate branch lengths across matching branches. Use `none` to omit them.

A direct one-tip input such as `A:2;` contributes its length just like the tip
inside `(A:2);`. Therefore a one-tip consensus can be used as input again
without losing its branch length, and direct and wrapped one-tip forms are
aggregated together consistently.

## Weighted consensus

### Command
```
nwkit consensus -i trees.nwk -o consensus.nwk \
  --weight-tsv weights.tsv
```

## Transfer support to a reference tree

### Command
```
nwkit consensus -i trees.nwk -o reference_supported.nwk \
  --reference reference.nwk
```

This mode keeps the reference topology and writes consensus support values to its internal branches.

## Other options

- `--support-scale percent|proportion`: scale used for output support values
- `--min-freq FLOAT`: minimum clade frequency used in greedy mode
- `--threads INT`: parse and summarize input trees with the requested number of workers

## References

- Margush, T.; McMorris, F.R. (1981). [Consensus n-trees](https://doi.org/10.1007/bf02459446). *Bulletin of Mathematical Biology* 43:239–244. Method: majority-rule consensus trees.
- Felsenstein, J. (1985). [Confidence Limits on Phylogenies: An Approach Using the Bootstrap](https://doi.org/10.2307/2408678). *Evolution* 39:783–791. Interpretation of support when the input collection consists of bootstrap replicates.
