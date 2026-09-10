## Overview

`nwkit nwk2table` converts a Newick tree into a tab-separated parent-child table.

The core columns are `branch_id`, `parent`, `name`, `dist`, and `support`.

## Basic example

### Command
```
nwkit nwk2table -i tree.nwk -o tree.tsv --format 0
```

### Example input (`tree.nwk`)
```text
((A:1,B:2)80:3,C:4);
```

### Example output (`tree.tsv`)

| branch_id | parent | name | dist | support |
| --- | --- | --- | --- | --- |
| 0 | -1 |  |  |  |
| 1 | 0 |  | 3.0 | 80.0 |
| 2 | 0 | C | 4.0 |  |
| 3 | 1 | A | 1.0 |  |
| 4 | 1 | B | 2.0 |  |

The row with `parent = -1` is the root. In this example, branch `1` is the internal branch subtending `A` and `B`, so its `support` value is `80.0`.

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
- `branch_id` uses the shared 0-based level-order node numbering described in [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions)

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for tree traversal and parent-child relationships. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
