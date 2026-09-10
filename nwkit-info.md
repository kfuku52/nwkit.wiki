## Overview

`nwkit info` prints a human-readable summary of one tree, including its size,
total branch length, structural conditions, and species parsed from tip names.

```bash
nwkit info --infile input.nwk
```

Example `input.nwk`:

```text
((Danio_rerio_gene1:1,Danio_rerio_gene2:1)clade1:1,Gadus_morhua_gene1:2)root;
```

Standard output (with the path abbreviated) is:

```text
Tree file PATH: /path/to/input.nwk
Tree length: 5.0
Number of leaves: 3
Number of nodes: 5
Number of singleton nodes: 0
Number of multifurcation nodes: 0
Number of nodes with zero branch length: 0
Number of nodes with negative branch length: 0
Number of species in the leaf name convention of GENUS_SPECIES_GENEID: 2
Species names: Danio_rerio, Gadus_morhua
```

The default species parser accepts `GENUS_SPECIES` and
`GENUS_SPECIES_SUFFIX`. For another convention, select `--species-parser`,
provide `--species-regex`, or use `--species-map-tsv`.

```bash
nwkit info --infile input.nwk \
  --species-regex '^([A-Za-z]+)\.([A-Za-z]+)\|'
```

For a label such as `Homo.sapiens|GENE1`, this reports `Homo_sapiens`.

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for tree traversal and structural summaries. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
