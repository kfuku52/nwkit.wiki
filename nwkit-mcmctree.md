## Overview

`nwkit mcmctree` prepares rooted Newick trees for
[PAML MCMCtree](https://github.com/abacus-gene/paml). It removes branch lengths
and support values, adds divergence-time constraints, and can add the
`nTips nTrees` header expected by MCMCtree.

Supported calibration forms are lower bounds, upper bounds, paired bounds,
and point estimates. Parameters such as the tail probability can be adjusted;
see the [PAML documentation](https://github.com/abacus-gene/paml/tree/master/doc)
for the calibration syntax and model interpretation.

PAML treefiles beginning with an `nTips nTrees` header can be passed through a
file or standard input. NWKIT also recognizes its legacy `>lower<upper`,
`>lower`, and `<upper` labels when calibration steps are chained.

## Adding selected constraints

Pipes can add several constraints. Use `--add-header` only in the last step so
that intermediate output contains Newick alone.

```bash
nwkit mcmctree \
  --infile input.nwk \
  --left-species Populus_trichocarpa \
  --right-species Arabidopsis_thaliana \
  --lower-bound 100 \
  --upper-bound 120 \
| nwkit mcmctree \
  --left-species Aquilegia_coerulea \
  --right-species Arabidopsis_thaliana \
  --lower-bound 130 \
  --upper-bound 130 \
  --add-header \
  --outfile output.trees
```

Example `input.nwk`:

```text
(Aquilegia_coerulea:0.24,((Arabidopsis_thaliana:0.37,Populus_trichocarpa:0.17)100:0.04,Vitis_vinifera:0.14)99:0.07);
```

Example `output.trees`:

```text
4 1
(Aquilegia_coerulea,((Arabidopsis_thaliana,Populus_trichocarpa)'B(100, 120, 0.025, 0.025)',Vitis_vinifera))'@130';
```

The header-bearing output can be passed to other NWKIT tree-reading commands;
they recognize and skip the PAML header centrally.

## Obtaining constraints from TimeTree

`--timetree point` and `--timetree ci` query
[TimeTree](https://timetree.org/) for current divergence-time estimates. This
requires an internet connection, and results may change as the external
service is updated. Rows without a usable estimate remain unconstrained; NWKIT
does not create a zero-width `B(0,0)` constraint.

```bash
nwkit mcmctree \
  --infile species_tree.nwk \
  --timetree ci \
  --add-header \
  --outfile calibrated.trees
```

Tip labels are parsed as species names. The default parser accepts
`GENUS_SPECIES` and `GENUS_SPECIES_SUFFIX`; suffix fields are ignored in the
taxonomy query. Repeated labels for one species are accepted only when those
tips form a monophyletic clade. Use `--species-parser`, `--species-regex`, or
`--species-map-tsv` when labels follow another convention.

Inspect the generated constraints before using them in an analysis, because
their availability and values come from the current TimeTree response rather
than a versioned NWKIT dataset.
