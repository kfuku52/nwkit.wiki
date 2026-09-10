## Overview

`nwkit prune` removes leaves selected by a regular expression (`--pattern`). With `--invert-match yes`, unmatched leaves are removed instead, so only matched leaves are kept.

Pruning can create internal nodes with only one child. These singleton nodes, including the root, are collapsed before output, and adjoining branch lengths are summed. If only one tip remains, it is written directly (for example, `A:4;`) rather than inside a singleton root wrapper.

## Examples

### 1. Remove tips matching a pattern

#### Command
```
nwkit prune --infile input.nwk --outfile output.nwk --pattern "B1|C2"
```

#### input.nwk
```
(((A1:2.0,(B1:1.0,B2:1.0):1.0):1.0,(A2:1.0,C1:1.0):2.0):1.0,C2:4.0):0.25;
```
![Input tree before pruning](https://github.com/user-attachments/assets/7161b2d1-f4c9-43d2-94d4-dad6b37dc00f)

#### output.nwk
```
((A1:2,B2:2):1,(A2:1,C1:1):2):1.25;
```
![Tree after pruning B1 and C2 and collapsing singleton nodes](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/prune-singletons.svg)

Tips `B1` and `C2` are removed. Singleton paths are collapsed without changing
distances between the remaining tips. The singleton root is promoted, and its
stem length is combined with the surviving child's length: `0.25 + 1 = 1.25`.
The figure marks the promoted root in blue and measures branch lengths from
that root. Its short left stub is only a drawing convention; the stem length
is retained in the Newick output.

### 2. Keep only matching leaves with `--invert-match`

With `--invert-match yes`, leaves that do **not** match the pattern are removed, effectively keeping only the matched leaves.

#### Command
```
nwkit prune --infile input.nwk --outfile output.nwk --pattern "A.*|B.*" --invert-match yes
```

#### input.nwk
```
(((A1:2.0,(B1:1.0,B2:1.0):1.0):1.0,(A2:1.0,C1:1.0):2.0):1.0,C2:4.0):0.25;
```

#### output.nwk
```
((A1:2,(B1:1,B2:1):1):1,A2:3):1.25;
```

Tips `C1` and `C2` are removed because they do not match the pattern `A.*|B.*`. Only tips whose names start with `A` or `B` are kept.

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for leaf pruning and tree manipulation. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
