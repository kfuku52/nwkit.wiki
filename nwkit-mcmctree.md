This page preserves existing links. Use the [current calibration and posterior conversion guide](https://github.com/kfuku52/nwkit/wiki/nwkit-mcmctree-tree) for `nwkit mcmctree-tree`; the old `nwkit mcmctree` spelling remains available. See also the [sampling and restart guide](https://github.com/kfuku52/nwkit/wiki/nwkit-mcmctree-run).

## Overview

`nwkit mcmctree-tree` prepares rooted Newick trees for
[PAML MCMCtree](https://github.com/abacus-gene/paml). Calibration mode removes
branch lengths and support values, adds divergence-time constraints, and can
add the `nTips nTrees` header expected by MCMCtree. Separate modes report
VertLife reference ages or summarize MCMCtree posterior samples.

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
nwkit mcmctree-tree \
  --infile input.nwk \
  --left-species Populus_trichocarpa \
  --right-species Arabidopsis_thaliana \
  --lower-bound 100 \
  --upper-bound 120 \
| nwkit mcmctree-tree \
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
nwkit mcmctree-tree \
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

## Reporting reference ages from VertLife

Use `--vertlife-dataset` with `--report` to look up divergence-age estimates
for the clades of a rooted amphibian tree. The tree can come from
[`nwkit constrain`](https://github.com/kfuku52/nwkit/wiki/nwkit-constrain#vertlife-backbone-and-dated-trees)
or from your own analysis.

```bash
nwkit mcmctree-tree --infile amphibians.dated.nwk \
  --vertlife-dataset amphibians-2018-consensus \
  --report node-ages.tsv --outfile amphibians.copy.nwk
```

A clade receives an `age_ma` estimate when its descendant species and
child-clade partition match the pruned reference. Rooted polytomies are
supported. Unmatched clades retain a status in the TSV with empty age
fields. The shortest and longest paths to retained tips describe the spread
in the reference branch lengths. Estimating uncertainty across trees requires
posterior samples.

This mode writes the input tree as Newick/NHX and reports point estimates
for reference. Calibration modes assign the priors used by PAML.
[VertLife guide and TSV columns](https://github.com/kfuku52/nwkit/blob/master/docs/guides/VERTLIFE.md)

## Converting `mcmc.txt` into a dated NHX tree

MCMCtree writes posterior ages for the fixed species-tree topology as columns
named `t_nNODE` in `mcmc.txt`. NWKIT reproduces PAML's node numbering (tips in
input order, followed by internal nodes in root-first preorder), validates
every retained sample against the parent-child chronology, and reconstructs
dated branch lengths.

```bash
nwkit mcmctree-tree \
  --infile species.trees \
  --posterior mcmc.txt \
  --posterior-point mean \
  --posterior-ci hpd \
  --posterior-ci-level 0.95 \
  --outfile dated.nhx
```

The output is ordinary Newick/NHX without a PAML header. Internal nodes carry
`age`, `age_mean`, `age_median`, `age_ci_low`, `age_ci_high`, `age_ci_kind`,
`age_ci_level`, and `mcmctree_node_id`; branch lengths are the selected parent
age minus child age. Existing calibration labels are retained as both labels
and normalized `calibration_*` properties.

Use `--posterior-point median` to select each node's median posterior age;
branch lengths are then the selected parent age minus child age. This is not
the median of each branch's sampled lengths. For example, parent ages
`5, 9, 10` and child ages `1, 8, 2` give a branch length of `9 - 2 = 7`,
whereas the sampled branch lengths `4, 1, 8` have median `4`.

Use `--posterior-ci equal-tail` for equal-tail intervals. `--posterior-burnin`
discards additional leading rows and `--posterior-thin` keeps every requested
row. MCMCtree normally writes `mcmc.txt` after its configured burn-in, so the
additional NWKIT burn-in defaults to zero.

The result composes with the rest of NWKIT:

```bash
nwkit mcmctree-tree -i species.trees --posterior mcmc.txt \
| nwkit draw -i - -o dated.svg \
    --scale-bar auto --branch-length-unit Ma
```

## Reading MCMCtree rendering outputs directly

All NWKIT tree readers accept:

- PAML treefiles beginning with `nTips nTrees`;
- MCMCtree `FigTree.tre` NEXUS files;
- the annotated species tree in the main MCMCtree text output; and
- normal Newick/NHX emitted by `nwkit mcmctree-tree --posterior`.

PAML/FigTree `[&95%HPD={lower,upper}]` and older
`[&95%={lower,upper}]` comments become `age_ci_*` NHX properties. They are
therefore available to later commands and are drawn automatically by
`nwkit draw`.

## Converting existing MCMCtree output

[`nwkit convert`](https://github.com/kfuku52/nwkit/wiki/nwkit-convert) handles
existing tree containers and time-unit conversion. `nwkit mcmctree` prepares
calibrations or computes summaries from posterior samples; `convert` retains
supplied interval methods and levels without recomputing them.

```sh
nwkit convert --infile mcmctree.out --from mcmctree-output --to figtree --time-factor 1000 --outfile FigTree.tre
nwkit convert --infile FigTree.tre --to nhx --outfile dated.nhx
```

## References

- Yang, Z. (2007). [PAML 4: Phylogenetic Analysis by Maximum Likelihood](https://doi.org/10.1093/molbev/msm088). *Molecular Biology and Evolution* 24:1586–1591. Software: the PAML package containing MCMCtree.
- Yang, Z.; Rannala, B. (2006). [Bayesian Estimation of Species Divergence Times Under a Molecular Clock Using Multiple Fossil Calibrations with Soft Bounds](https://doi.org/10.1093/molbev/msj024). *Molecular Biology and Evolution* 23:212–226. Method: Bayesian dating with fossil calibrations and soft bounds.
- dos Reis, M.; Yang, Z. (2011). [Approximate Likelihood Calculation on a Phylogeny for Bayesian Estimation of Divergence Times](https://doi.org/10.1093/molbev/msr045). *Molecular Biology and Evolution* 28:2161–2172. Method: approximate likelihood calculation for divergence-time estimation.
