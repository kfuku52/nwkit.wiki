## Overview

`nwkit label` adds unique labels to unnamed nodes. This is useful for preparing trees for downstream analyses that require all nodes to have names, such as [PAML](https://github.com/abacus-gene/paml)'s `codeml` or other phylogenetic tools.

- `--target` specifies which nodes to label: `all`, `root`, `leaf`, or `intnode`
- `--prefix` sets the prefix for generated labels (default: `n`)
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
((A:1,B:1)n1:1,(C:1,D:1)n2:1)n0:0;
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
((A:1,B:1)AB:1,(C:1,D:1)n1:1)n0:0;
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
((node3:1,node4:1)node1:1,(node5:1,node6:1)node2:1)node0:0;
```

With `--force yes`, all node names (including leaf names) are overwritten with the specified prefix followed by a sequential number.
