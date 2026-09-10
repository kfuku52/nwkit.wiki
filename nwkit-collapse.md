## Overview

`nwkit collapse` removes internal branches that fail a support threshold and/or are shorter than a branch-length threshold.

This is useful for simplifying weakly supported regions before plotting or downstream comparison.

After the requested branches are deleted, any resulting singleton nodes are also collapsed. With `--preserve-branch-length yes`, all adjoining lengths are summed; a one-tip result is written as a direct leaf rather than a singleton root wrapper.

## Collapse by support

### Command
```
nwkit collapse -i tree.nwk -o collapsed.nwk \
  --format 0 \
  --min-support 70
```

Internal branches with support smaller than `70` are deleted.

### Example input (`tree.nwk`)
```text
((A:1,B:1)40:1,(C:1,D:1)90:1);
```

### Example output (`collapsed.nwk`)
```text
((C:1,D:1)90:1,A:2,B:2);
```

In this example, the weakly supported `A+B` clade is collapsed and its deleted branch length is added to the descendant branches.

## Collapse by branch length

### Command
```
nwkit collapse -i tree.nwk -o collapsed.nwk \
  --max-dist 1e-6
```

Internal branches with branch length less than or equal to the threshold are deleted.

## Other options

- `--preserve-branch-length yes|no`: when `yes`, the deleted branch length is added to descendant branches

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for branch deletion and tree simplification. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
