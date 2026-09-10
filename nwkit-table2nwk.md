## Overview

`nwkit table2nwk` converts a tab-separated parent-child table back into a Newick tree.

The required columns are `branch_id` and `parent`.

## Basic example

### Command
```
nwkit table2nwk -i tree.tsv -o tree.nwk
```

If the table also contains `name`, `dist`, and `support`, those values are transferred to the output tree.

### Example input (`tree.tsv`)

| branch_id | parent | name | dist | support |
| --- | --- | --- | --- | --- |
| 0 | -1 |  |  |  |
| 1 | 0 |  | 3 | 80 |
| 2 | 0 | C | 4 |  |
| 3 | 1 | A | 1 |  |
| 4 | 1 | B | 2 |  |

### Example output (`tree.nwk`)
```text
((A:1,B:2)80:3,C:4);
```

This table describes the same tree as the `nwk2table` example: branch `1` is the internal branch joining `A` and `B`, and its `support` value becomes the internal support label in the output Newick.

## Output format selection

### Command
```
nwkit table2nwk -i tree.tsv -o tree.nwk \
  --outformat 1
```

When `--outformat auto` is used, NWKIT chooses a suitable Newick format based on whether the table defines internal support values or internal node names.

`branch_id` values must be unique integers, every non-root `parent` must exist, the graph must be acyclic and connected, and exactly one row must have `parent = -1`. See [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions) for the complete shared schema summary.

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for tree construction and serialization. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
