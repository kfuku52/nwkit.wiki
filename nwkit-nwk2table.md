## Overview

`nwkit nwk2table` converts a Newick tree into a tab-separated parent-child table.

The core columns are `branch_id`, `parent`, `name`, `dist`, and `support`.

## Basic example

### Command
```
nwkit nwk2table -i tree.nwk -o tree.tsv
```

## Adding sister and age columns

### Command
```
nwkit nwk2table -i tree.nwk -o tree.tsv \
  --sister yes \
  --age yes
```

`--age yes` requires an ultrametric tree.

## Notes

- `parent = -1` indicates the root row
- `support` is blank when the tree does not define a meaningful internal support value
