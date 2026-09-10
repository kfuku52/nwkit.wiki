## Overview

`nwkit shuffle` randomizes topology, labels, and/or branch lengths. Set
`--seed` whenever an exact result must be reproducible.

This example shuffles only labels:

```bash
nwkit shuffle \
  --infile input.nwk \
  --label yes \
  --branch-length no \
  --topology no \
  --seed 7 \
  --outfile output.nwk
```

Input:

```text
((A:1,B:2)AB:3,(C:4,D:5)CD:6)root;
```

Output:

```text
((D:1,B:2)AB:3,(A:4,C:5)CD:6)root;
```

The tree structure, branch lengths, and internal labels stay in place; only
leaf labels are permuted. Without `--seed`, repeated runs intentionally differ.

The Robinson–Foulds summary written to standard error has a maximum of `0` for
a one-tip tree. RF calculation requires non-empty tip labels; if either tree
contains a missing, empty, or whitespace-only tip label, the calculation is
skipped with an explanatory message while the shuffled tree is still written.

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for tree manipulation used in randomization workflows. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
