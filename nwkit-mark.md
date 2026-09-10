## Overview

`nwkit mark` appends or prepends text to selected node labels. Leaves are selected with a regular expression, and `--target` determines whether to mark those leaves, their MRCA, or the entire selected clade. This is useful for marking foreground branches for tools such as [PAML](https://github.com/abacus-gene/paml) `codeml` (`--insert-text "#1"`) or [HyPhy](https://github.com/veg/hyphy) RELAX (`--insert-text "{Foreground}"`).

## Examples

### Command
```
nwkit mark --infile input.nwk --pattern "A.*|B.*" --insert-text "#1" --target clade --target-only-clade yes --outfile output.nwk
```

### input.nwk
```
(((A1:2.0,(B1:1.0,B2:1.0):1.0):1.0,(A2:1.0,C1:1.0):2.0):1.0,C2:4.0):0.25;
```

### output.nwk
```
(((A1#1:2,(B1#1:1,B2#1:1)#1:1)#1:1,(A2#1:1,C1:1):2):1,C2:4):0.25;
```

## Target specification
<img width="660" alt="How leaf, MRCA, and clade targets select nodes for marking" src="https://github.com/kfuku52/nwkit/assets/19270515/776431bd-a97d-4f2f-9b13-13d0d69d1669">

The `--target` option controls which nodes are marked:

### --target leaf
Only the matched leaves are marked. Internal nodes are not affected.
```
nwkit mark --pattern "B.*" --insert-text "#1" --target leaf
```
```
(((A1:2,(B1#1:1,B2#1:1):1):1,(A2:1,C1:1):2):1,C2:4):0.25;
```
`B1` and `B2` are marked. Their parent node and other internal nodes are not marked.

### --target mrca
Only the MRCA node of all matched leaves is marked.
```
nwkit mark --pattern "B.*" --insert-text "#1" --target mrca --target-only-clade yes
```
```
(((A1:2,(B1:1,B2:1)#1:1):1,(A2:1,C1:1):2):1,C2:4):0.25;
```
Only the parent node of `B1` and `B2` is marked. The leaves themselves are not marked.

### --target clade
All nodes in the clade containing the matched leaves are marked (MRCA + all its descendants).
```
nwkit mark --pattern "B.*" --insert-text "#1" --target clade --target-only-clade yes
```
```
(((A1:2,(B1#1:1,B2#1:1)#1:1):1,(A2:1,C1:1):2):1,C2:4):0.25;
```
The MRCA of `B1`/`B2` and the leaves `B1`/`B2` are all marked.

### `--target-only-clade`
Controls the scope of the MRCA/clade:
- `--target-only-clade yes` (default): find the MRCA whose clade contains **only** target leaves
- `--target-only-clade no`: find the MRCA that contains **all** target leaves, even if non-target leaves are also included

## Other options

- `--insert-position prefix|suffix` (default: `suffix`): insert the text before or after the existing label
- `--insert-separator` (default: `""`): separator between the existing label and the inserted text

## References

- Yang, Z. (2007). [PAML 4: Phylogenetic Analysis by Maximum Likelihood](https://doi.org/10.1093/molbev/msm088). *Molecular Biology and Evolution* 24:1586–1591. Downstream application: foreground branch labels for codeml analyses.
- Wertheim, J.O. et al. (2015). [RELAX: Detecting Relaxed Selection in a Phylogenetic Framework](https://doi.org/10.1093/molbev/msu400). *Molecular Biology and Evolution* 32:820–832. Downstream application: foreground/reference branch sets for RELAX; NWKIT prepares labels and does not run this test.
