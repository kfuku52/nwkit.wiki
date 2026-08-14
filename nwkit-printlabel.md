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
