## Overview
`nwkit skim` identifies clades with shared trait values and samples a specified number of leaves from each clade.

The trait table must be tab-delimited with a unique, non-empty `leaf_name` key. Use `--seed` when random choices or ties must be reproducible.

After sampling, singleton nodes created by pruning are collapsed while preserving path lengths. If the result contains one sampled leaf, it is written directly as a one-tip Newick rather than inside a singleton root wrapper.

## 1. Sample one leaf per clade with the same trait value

### Command
```
nwkit skim \
  --infile input.nwk \
  --outfile output.nwk \
  --trait trait.tsv \
  --retain-per-clade 1 \
  --group-by photosynthesis_pathway \
  --prioritize-non-missing yes \
  --filter-by busco_completeness \
  --filter-mode descending \
  --group-table-prefix output \
  --seed 1
```

### input.nwk
```
(((Rhizophora_mangle,Rhizophora_stylosa),(Euphorbia_lathyris,Euphorbia_maculata)),((Oryza_australiensis,Oryza_meridionalis,Oryza_rufipogon),((Stipagrostis_hirtigluma,(Aristida_congesta,Aristida_purpurea)),((Arundinella_fluviatilis,Arundinella_hirta),(Panicum_bisulcatum,Panicum_coloratum,Panicum_hallii)))));
```
### trait.tsv
| leaf_name               | photosynthesis_pathway | busco_completeness |
| ----------------------- | ---------------------- | ------------------ |
| Aristida_congesta       | C4                     | 69.9               |
| Aristida_purpurea       | C4                     | 79.9               |
| Arundinella_fluviatilis |                        | 69.5               |
| Arundinella_hirta       | C4                     | 66.3               |
| Oryza_australiensis     | C3                     | 66.4               |
| Oryza_meridionalis      | C3                     | 63.6               |
| Oryza_rufipogon         | C3                     | 54.4               |
| Panicum_bisulcatum      | C3                     | 58.7               |
| Panicum_coloratum       | C4                     | 57.3               |
| Panicum_hallii          | C4                     | 69.2               |
| Euphorbia_lathyris      | C3                     | 79.2               |
| Euphorbia_maculata      | C4                     | 83.1               |
| Rhizophora_mangle       | C3                     | 72.5               |
| Rhizophora_stylosa      | C3                     | 77.3               |
| Stipagrostis_hirtigluma | C4                     | 59.6               |

<img width="800" height="400" alt="input" src="https://github.com/user-attachments/assets/34d39c1b-3c22-4466-a365-8783d275f173" />

### output.nwk
```
(((Euphorbia_lathyris,Euphorbia_maculata),Rhizophora_stylosa),((((Panicum_bisulcatum,Panicum_coloratum,Panicum_hallii),Arundinella_hirta),Aristida_purpurea),Oryza_australiensis));
```

![Sampled topology colored by photosynthesis pathway, with BUSCO completeness beside each tip](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/skim-sampled.svg)

The input has no branch lengths, and the output does not invent them. The
figure uses unit-length branches only for layout; horizontal distances do
not represent evolutionary distance. Blue tip labels indicate C3, orange
labels indicate C4, and the badges show `busco_completeness`.

### output.all.tsv
|leaf_name|photosynthesis_pathway|busco_completeness|group|
|--|--|--|--|
|Rhizophora_mangle|C3|72.5|1|
|Rhizophora_stylosa|C3|77.3|1|
|Euphorbia_lathyris|C3|79.2|2|
|Euphorbia_maculata|C4|83.1|3|
|Oryza_meridionalis|C3|63.6|4|
|Oryza_rufipogon|C3|54.4|4|
|Oryza_australiensis|C3|66.4|4|
|Aristida_congesta|C4|69.9|5|
|Stipagrostis_hirtigluma|C4|59.6|5|
|Aristida_purpurea|C4|79.9|5|
|Arundinella_fluviatilis||69.5|6|
|Arundinella_hirta|C4|66.3|6|
|Panicum_bisulcatum|C3|58.7|7|
|Panicum_coloratum|C4|57.3|8|
|Panicum_hallii|C4|69.2|9|

### output.sampled.tsv

| leaf_name           | photosynthesis_pathway | busco_completeness | group |
| ------------------- | ---------------------- | ------------------ | ----- |
| Rhizophora_stylosa  | C3                     | 77.3               | 1     |
| Euphorbia_lathyris  | C3                     | 79.2               | 2     |
| Euphorbia_maculata  | C4                     | 83.1               | 3     |
| Oryza_australiensis | C3                     | 66.4               | 4     |
| Aristida_purpurea   | C4                     | 79.9               | 5     |
| Arundinella_hirta   | C4                     | 66.3               | 6     |
| Panicum_bisulcatum  | C3                     | 58.7               | 7     |
| Panicum_coloratum   | C4                     | 57.3               | 8     |
| Panicum_hallii      | C4                     | 69.2               | 9     |

## 2. Sample one leaf per minimal clade with mixed trait values (contrastive clade)

### Command

```bash
nwkit skim \
  --infile input.nwk \
  --outfile output.nwk \
  --trait trait.tsv \
  --retain-per-clade 1 \
  --group-by photosynthesis_pathway \
  --prioritize-non-missing yes \
  --filter-by busco_completeness \
  --filter-mode descending \
  --only-contrastive-clades yes \
  --group-table-prefix output \
  --seed 1
```

### output.nwk
```
((Euphorbia_lathyris,Euphorbia_maculata),(Panicum_bisulcatum,Panicum_coloratum,Panicum_hallii));
```

![Sampled contrastive clades colored by photosynthesis pathway, with BUSCO completeness beside each tip](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/skim-contrastive.svg)

As above, branch lengths remain absent from the output; the figure uses
unit-length branches for layout only.

### output.all.tsv

| leaf_name               | photosynthesis_pathway | busco_completeness | group | contrastive_clade |
| ----------------------- | ---------------------- | ------------------ | ----- | ----------------- |
| Rhizophora_mangle       | C3                     | 72.5               | 1     |                   |
| Rhizophora_stylosa      | C3                     | 77.3               | 1     |                   |
| Euphorbia_lathyris      | C3                     | 79.2               | 2     | 2                 |
| Euphorbia_maculata      | C4                     | 83.1               | 3     | 2                 |
| Oryza_meridionalis      | C3                     | 63.6               | 4     |                   |
| Oryza_rufipogon         | C3                     | 54.4               | 4     |                   |
| Oryza_australiensis     | C3                     | 66.4               | 4     |                   |
| Aristida_congesta       | C4                     | 69.9               | 5     |                   |
| Stipagrostis_hirtigluma | C4                     | 59.6               | 5     |                   |
| Aristida_purpurea       | C4                     | 79.9               | 5     |                   |
| Arundinella_fluviatilis |                        | 69.5               | 6     |                   |
| Arundinella_hirta       | C4                     | 66.3               | 6     |                   |
| Panicum_bisulcatum      | C3                     | 58.7               | 7     | 1                 |
| Panicum_coloratum       | C4                     | 57.3               | 8     | 1                 |
| Panicum_hallii          | C4                     | 69.2               | 9     | 1                 |

### output.sampled.tsv

|leaf_name|photosynthesis_pathway|busco_completeness|group|contrastive_clade|
|--|--|--|--|--|
|Euphorbia_lathyris|C3|79.2|2|2|
|Euphorbia_maculata|C4|83.1|3|2|
|Panicum_bisulcatum|C3|58.7|7|1|
|Panicum_coloratum|C4|57.3|8|1|
|Panicum_hallii|C4|69.2|9|1|

`--group-table-prefix output` creates `output.all.tsv` and `output.sampled.tsv`, the two tables shown above. The historical `--output-groupfile yes` form remains a deprecated compatibility interface.

Trait-table missing values and unmatched leaves follow the shared [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions).

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for clade traversal and leaf sampling. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
