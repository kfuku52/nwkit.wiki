## Overview

`nwkit cladefreq` summarizes how often each internal clade appears in a collection of rooted trees.

The output is a tab-separated table with the clade leaf set, clade size, weighted count, and frequency.

## Basic example

### Command
```
nwkit cladefreq -i trees.nwk -o cladefreq.tsv
```

The input may contain multiple Newick trees in one file, one after another.

## Weighted frequencies

### Command
```
nwkit cladefreq -i trees.nwk -o cladefreq.tsv \
  --weight_tsv weights.tsv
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

- `--support_scale percent|proportion`: report clade frequencies as percentages or proportions
