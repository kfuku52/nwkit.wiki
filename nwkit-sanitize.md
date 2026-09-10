## Overview

`nwkit sanitize` eliminates non-standard Newick flavors and standardizes the format. It performs three operations:

- **Singleton removal** (`--remove-singleton yes`, default): collapses singleton nodes (internal nodes with only one child), including the root and chains ending in one tip. The adjoining branch lengths are summed. A one-tip result is written directly, for example `A:6;`, rather than as `(A:6);`.
- **Polytomy resolution** (`--resolve-polytomy yes`, default: `no`): resolves multifurcations into a series of dichotomies with zero-length branches.
- **Name quoting** (`--name-quote`): adds quote characters around leaf names. Values are `single`, `double`, or `none` (default).

## Examples

### 1. Remove singleton and add single quotes

In this example, the singleton node between `(a,b)` and the root is collapsed, and single quotation marks are introduced to the tip labels.

#### Command
```
nwkit sanitize --name-quote single --infile input.nwk --outfile output.nwk
```

#### input.nwk
```
((((a:1,b:1):1):1,c:1):1,((d:1,e:1):1,f:1):1):0;
```

#### output.nwk
```
(('c':1,('a':1,'b':1):2):1,(('d':1,'e':1):1,'f':1):1):0;
```

The singleton `((a:1,b:1):1):1` is collapsed and its branch lengths are summed (`1+1=2`), resulting in `('a':1,'b':1):2`.

### 2. Add double quotes without singleton removal

#### Command
```
nwkit sanitize --name-quote double --remove-singleton no --infile input.nwk --outfile output.nwk
```

This adds double quotes around leaf names while preserving singleton nodes.

### 3. Resolve polytomies (multifurcations)

Polytomy nodes (internal nodes with more than 2 children) can be resolved into a series of dichotomies with zero-length branches. This is useful for compatibility with programs that require fully bifurcating trees.

#### Command
```
nwkit sanitize --resolve-polytomy yes --remove-singleton no --infile input.nwk --outfile output.nwk
```

#### input.nwk
```
((A:1,B:1,C:1):1,(D:1,E:1,F:1):1);
```

#### output.nwk
```
(((A:1,B:1)0:0,C:1):1,((D:1,E:1)0:0,F:1):1);
```

Each 3-way polytomy is resolved into two dichotomies. Newly created internal branches have zero length. Original leaf branch lengths are preserved.

**Note**: The resolution is deterministic (same input always produces the same output), but the introduced bifurcations are arbitrary and do not reflect real phylogenetic relationships. This option should only be used for compatibility with programs that require fully bifurcating trees.

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for tree parsing and topology manipulation. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
