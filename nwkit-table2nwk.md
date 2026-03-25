## Overview

`nwkit table2nwk` converts a tab-separated parent-child table back into a Newick tree.

The required columns are `branch_id` and `parent`.

## Basic example

### Command
```
nwkit table2nwk -i tree.tsv -o tree.nwk
```

If the table also contains `name`, `dist`, and `support`, those values are transferred to the output tree.

## Output format selection

### Command
```
nwkit table2nwk -i tree.tsv -o tree.nwk \
  --outformat 1
```

When `--outformat auto` is used, NWKIT chooses a suitable Newick format based on whether the table defines internal support values or internal node names.
