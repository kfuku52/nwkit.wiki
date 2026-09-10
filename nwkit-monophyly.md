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
  --group-by habitat
```

The trait table must contain a `leaf_name` column and the selected grouping column.

### Example input (`tree.nwk`)
```text
(((A:1,B:1):1,C:1):1,(D:1,E:1):1);
```

### Example input (`traits.tsv`)

| leaf_name | habitat |
| --- | --- |
| A | x |
| B | x |
| C | y |
| D | z |
| E | y |

### Example output (`monophyly.tsv`)

| group | status | is_monophyletic | num_target_taxa | num_mrca_taxa | num_intruder_taxa | target_taxa | intruder_taxa |
| --- | --- | --- | --- | --- | --- | --- | --- |
| x | monophyletic | True | 2 | 2 | 0 | A,B |  |
| y | polyphyletic | False | 2 | 5 | 3 | C,E | A,B,D |
| z | monophyletic | True | 1 | 1 | 0 | D |  |

## Unrooted mode

### Command
```
nwkit monophyly -i tree.nwk -o monophyly.tsv \
  --trait traits.tsv \
  --group-by habitat \
  --unrooted yes
```

## Other options

- `--fail-on-non-monophyly yes|no`: exit with a non-zero status when any group is not monophyletic

The trait table and output taxon-set columns follow the shared [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions).

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for clade membership and monophyly queries. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
