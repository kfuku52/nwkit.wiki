## Overview

`nwkit printlabel` searches node labels with a regular expression and prints
the matches. Use `--target` to restrict the search to a node class.

Example `input.nwk`:

```text
((Populus_trichocarpa_gene1:1,Arabidopsis_thaliana_gene1:1)clade1:1,(Populus_trichocarpa_gene2:1,Oryza_sativa_gene1:1)clade2:1)root;
```

```bash
nwkit printlabel \
  --infile input.nwk \
  --pattern 'Populus_trichocarpa_.*'
```

Standard output:

```text
Populus_trichocarpa_gene1
Populus_trichocarpa_gene2
```

## Print sister labels

`--sister yes` prints the sister of each matched node rather than the matched
node itself:

```bash
nwkit printlabel \
  --infile input.nwk \
  --pattern 'Populus_trichocarpa_.*' \
  --sister yes
```

```text
Arabidopsis_thaliana_gene1
Oryza_sativa_gene1
```

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for node traversal and label queries. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
