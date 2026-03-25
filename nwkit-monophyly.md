## Overview

`nwkit monophyly` tests whether species-defined or trait-defined groups are monophyletic in a tree.

The output is a tab-separated table containing one row per group.

## Species-based grouping

### Command
```
nwkit monophyly -i tree.nwk -o monophyly.tsv
```

When no trait table is provided, groups are inferred from the configured species parser.

## Trait-based grouping

### Command
```
nwkit monophyly -i tree.nwk -o monophyly.tsv \
  --trait traits.tsv \
  --group_by habitat
```

The trait table must contain a `leaf_name` column and the selected grouping column.

## Unrooted mode

### Command
```
nwkit monophyly -i tree.nwk -o monophyly.tsv \
  --trait traits.tsv \
  --group_by habitat \
  --unrooted yes
```

## Other options

- `--fail_on_non_monophyly yes|no`: exit with a non-zero status when any group is not monophyletic
