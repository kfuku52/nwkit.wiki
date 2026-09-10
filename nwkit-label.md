## Overview

`nwkit label` adds unique labels to unnamed nodes. This is useful for preparing trees for downstream analyses that require all nodes to have names, such as [PAML](https://github.com/abacus-gene/paml)'s `codeml` or other phylogenetic tools.

- `--target` specifies which nodes to label: `all`, `root`, `leaf`, or `intnode`
- `--prefix` sets the prefix for generated labels (default: `n`)
- `--start` sets the first candidate integer (default: `0`); level-order numbering skips names reserved by other nodes
- `--force` controls whether to overwrite existing node names

By default (`--force no`), only unnamed nodes receive new labels. Existing names are preserved.

## Examples

### Labeling internal nodes

#### Command
```
nwkit label --infile input.nwk --target intnode --outfile output.nwk
```

#### input.nwk
```
((A:1,B:1):1,(C:1,D:1):1);
```

#### output.nwk
```
((A:1,B:1)n1:1,(C:1,D:1)n2:1)n0;
```

The three unnamed internal nodes receive labels `n0`, `n1`, and `n2`. Leaf names (`A`, `B`, `C`, `D`) are preserved.

### Preserving existing names

#### Command
```
nwkit label --infile input.nwk --target all --outfile output.nwk
```

#### input.nwk
```
((A:1,B:1)AB:1,(C:1,D:1):1);
```

#### output.nwk
```
((A:1,B:1)AB:1,(C:1,D:1)n1:1)n0;
```

With `--force no` (default), the existing internal node name `AB` is preserved. Only the two unnamed nodes are labeled.

### Force overwrite with custom prefix

#### Command
```
nwkit label --infile input.nwk --target all --prefix node --force yes --outfile output.nwk
```

#### input.nwk
```
((A:1,B:1):1,(C:1,D:1):1);
```

#### output.nwk
```
((node3:1,node4:1)node1:1,(node5:1,node6:1)node2:1)node0;
```

With `--force yes`, all node names (including leaf names) are overwritten with the specified prefix followed by a sequential number.

## Starting at one

```sh
nwkit label --infile input.nwk --target intnode --prefix s --start 1 --force yes --outfile output.nwk
```

For `((A:1,B:1):1,(C:1,D:1):1);`, the output is
`((A:1,B:1)s2:1,(C:1,D:1)s3:1)s1;`. Leaf names and branch lengths are retained.
`--start` is available from NWKIT 0.43.7.

## References

- Yang, Z. (2007). [PAML 4: Phylogenetic Analysis by Maximum Likelihood](https://doi.org/10.1093/molbev/msm088). *Molecular Biology and Evolution* 24:1586–1591. Downstream application: preparing named tree nodes for PAML workflows.
