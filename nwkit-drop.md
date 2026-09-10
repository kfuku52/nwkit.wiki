## Overview

`nwkit drop` removes selected node or branch values while retaining tree
topology.

- `--name yes` removes node labels.
- `--support yes` removes support values.
- `--length yes` removes branch lengths.
- `--target all|root|leaf|intnode` selects the affected node class.
- `--fill VALUE` replaces selected values instead of omitting them.

## Drop internal-node names

```bash
nwkit drop \
  --infile input.nwk \
  --target intnode \
  --name yes \
  --outfile output.nwk
```

Input:

```text
((A:1,B:1)clade_AB:1,(C:1,D:1)clade_CD:1)root;
```

Output:

```text
((A:1,B:1):1,(C:1,D:1):1);
```

Leaf names and branch lengths are preserved while the two clade labels and
root label are omitted.

## Replace leaf names

```bash
nwkit drop \
  --infile input.nwk \
  --target leaf \
  --name yes \
  --fill unknown \
  --outfile output.nwk
```

With the same input, the output is:

```text
((unknown:1,unknown:1)clade_AB:1,(unknown:1,unknown:1)clade_CD:1)root;
```

`--fill` must be numeric when dropping support values or branch lengths.

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for node and branch property editing. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
- Zmasek, C.M.; Eddy, S.R. (2001). [ATV: display and manipulation of annotated phylogenetic trees](https://doi.org/10.1093/bioinformatics/17.4.383). *Bioinformatics* 17:383–384. Format background for the annotated-tree properties used by this command.
