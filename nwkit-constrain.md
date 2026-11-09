## Overview

`nwkit constrain` builds a species-tree-like Newick tree for use as a
topological constraint. It was developed for analyses involving horizontal
gene transfer (see
[Fukushima & Pollock 2023](https://www.nature.com/articles/s41559-022-01932-7)),
but it can also constrain ordinary tree searches when the selected taxonomic
groups are defensible assumptions.

Species-aware matching accepts `GENUS SPECIES`, `GENUS_SPECIES`, and
`GENUS_SPECIES_SUFFIX`. The suffix is preserved in output but omitted from the
taxonomy query.

After taxa are matched and optional `--collapse yes` gene collapsing is
complete, singleton internal nodes are removed. This cleanup occurs after
duplicate gene tips are collapsed, so that operation cannot leave unary
clades. A constraint containing only one matched label is written as a direct
leaf.

## NCBI Taxonomy backbone

```bash
nwkit constrain \
  --backbone ncbi \
  --species-list gene_list.txt \
  --rank family \
  --outfile constraint.nwk
```

`gene_list.txt` contains one sequence or gene label per line, for example:

```text
Arabidopsis_thaliana_gene1
Arabidopsis_thaliana_gene2
Capsella_rubella_gene1
Oryza_sativa_gene1
```

This mode queries the locally cached ETE/NCBI Taxonomy database and therefore
may download taxonomy data on first use. `--rank` controls the highest
taxonomic resolution retained in the constraint. Inspect the result: taxonomy
provides a constraint assumption, not phylogenetic evidence from the input
sequences.

## User-provided backbone

Use `--backbone user` to expand the species tips of a supplied tree into the
matching sequence labels:

```bash
nwkit constrain \
  --infile species_tree.nwk \
  --species-list gene_list.txt \
  --backbone user \
  --outfile constraint.nwk
```

Example `species_tree.nwk`:

```text
((Homo_sapiens,Pan_troglodytes),Mus_musculus);
```

Example `gene_list.txt`:

```text
Homo_sapiens_gene1
Homo_sapiens_gene2
Pan_troglodytes_gene1
Mus_musculus_gene1
```

Output:

```text
(((Homo_sapiens_gene1,Homo_sapiens_gene2),Pan_troglodytes_gene1),Mus_musculus_gene1);
```

`--backbone ncbi_user` combines compatible NCBI ranks with the supplied
backbone and may resolve multifurcations. Any added resolution is still an
explicit constraint assumption.

## VertLife backbone and dated trees

Select the Jetz and Pyron amphibian consensus with
`--backbone vertlife --vertlife-dataset amphibians-2018-consensus`.
Supply a UTF-8 list with one species or sequence label per line. For example,
`amphibians.txt` can contain the following four species.

```text
Xenopus_laevis
Xenopus_tropicalis
Bufo_bufo
Rana_temporaria
```

```bash
nwkit constrain --backbone vertlife --vertlife-dataset amphibians-2018-consensus \
  --species-list amphibians.txt --branch-length original --report matches.tsv \
  --outfile amphibians.dated.nwk
```

The default `--branch-length none` writes a topology constraint.
`--branch-length original` retains branch durations in millions of years and
sums edges collapsed while subsetting. Dated output requires at least two
species. Use `--collapse yes` to combine multiple input labels for a species
into a single tip with the reference name. The match report records resolved
names, unmatched labels, and source provenance.

NWKIT verifies the downloaded reference by SHA-256. Use `--download-dir`
for a shared cache or `--vertlife-file` for a verified offline copy.
[VertLife guide](https://github.com/kfuku52/nwkit/blob/master/docs/guides/VERTLIFE.md) ·
[Reference data and citation](https://doi.org/10.5061/dryad.cc3n6j5)

## References

- Schoch, C.L. et al. (2020). [NCBI Taxonomy: a comprehensive update on curation, resources and tools](https://doi.org/10.1093/database/baaa062). *Database* 2020:baaa062. Data source: taxonomic lineages used to construct taxonomic constraints.
- Fukushima, K.; Pollock, D.D. (2023). [Detecting macroevolutionary genotype–phenotype associations using error-corrected rates of protein convergence](https://doi.org/10.1038/s41559-022-01932-7). *Nature Ecology & Evolution* 7:155–170. Application context: the study linked in the overview; this is not a general validation of taxonomy-based constraints.
