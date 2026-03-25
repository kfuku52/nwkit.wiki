## Overview

`nwkit collapse` removes internal branches that fail a support threshold and/or are shorter than a branch-length threshold.

This is useful for simplifying weakly supported regions before plotting or downstream comparison.

## Collapse by support

### Command
```
nwkit collapse -i tree.nwk -o collapsed.nwk \
  --min_support 70
```

Internal branches with support smaller than `70` are deleted.

## Collapse by branch length

### Command
```
nwkit collapse -i tree.nwk -o collapsed.nwk \
  --max_dist 1e-6
```

Internal branches with branch length less than or equal to the threshold are deleted.

## Other options

- `--preserve_branch_length yes|no`: when `yes`, the deleted branch length is added to descendant branches
