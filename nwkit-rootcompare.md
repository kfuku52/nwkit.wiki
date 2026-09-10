## Overview

`nwkit rootcompare` evaluates alternative rooting methods on one tree, writes
their best positions to a TSV table, and marks every best position (including
ties) on one unrooted PDF tree. It is intended for comparing the evidence
before choosing a root; it does not produce a rooted Newick tree. Use
[`nwkit root`](https://github.com/kfuku52/nwkit/wiki/nwkit-root) to apply the
chosen method.

The following figure was generated from nwkit's committed
[`rootcompare` test tree](https://github.com/kfuku52/nwkit/blob/master/tests/data/rootcompare_gene.nwk)
with all nine applicable methods enabled:

![Nine rooting methods compared on one unrooted gene tree](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/rootcompare-all-methods.png)

Here, midpoint, MAD, and MV choose exact positions on the same terminal edge.
Outgroup, reconciliation, and all three taxonomy sources select that edge
without specifying a within-edge position. Root transfer selects a different
edge and preserves the usable root-edge ratio from the reference tree.

## Basic command

```bash
nwkit rootcompare \
  --infile gene_tree.nwk \
  --figure-out rooting-comparison.pdf \
  --outfile rooting-comparison.tsv
```

`--figure-out` is required. `--outfile` defaults to standard output, as with
other table-producing nwkit commands.

The figure above used the equivalent of:

```bash
nwkit rootcompare \
  --infile rootcompare_gene.nwk \
  --infile2 rootcompare_reference.nwk \
  --species-tree rootcompare_species.nwk \
  --outgroup Gallus_gallus_g1 \
  --figure-out rooting-comparison.pdf \
  --outfile rooting-comparison.tsv \
  --layout-report rooting-comparison-layout.json
```

## Example input files

The figure uses the following three Newick files. They are shown here exactly
as used so the example can be copied without following the repository links.

### rootcompare_gene.nwk (`--infile`)

```text
(((Homo_sapiens_g1:0.8,Pan_troglodytes_g1:1.1):0.5,Gorilla_gorilla_g1:1.8):0.7,((Mus_musculus_g1:0.6,Rattus_norvegicus_g1:0.9):1.4,(Canis_lupus_g1:0.7,Felis_catus_g1:1.3):0.5):0.8,Gallus_gallus_g1:4.2);
```

This is the unrooted gene tree whose candidate root positions are compared.
The same file is available
[`in the repository`](https://github.com/kfuku52/nwkit/blob/master/tests/data/rootcompare_gene.nwk).

### rootcompare_reference.nwk (`--infile2`)

```text
(((Homo_sapiens_g1:0.8,Pan_troglodytes_g1:1.1):0.5,Gorilla_gorilla_g1:1.8):0.4,(Gallus_gallus_g1:4.2,((Mus_musculus_g1:0.6,Rattus_norvegicus_g1:0.9):1.4,(Canis_lupus_g1:0.7,Felis_catus_g1:1.3):0.5):0.8):0.3);
```

This rooted reference tree enables the transfer method. Its two root-child
lengths, `0.4` and `0.3`, place the transferred root at an exact `4/7` ratio.
The same file is available
[`in the repository`](https://github.com/kfuku52/nwkit/blob/master/tests/data/rootcompare_reference.nwk).

### rootcompare_species.nwk (`--species-tree`)

```text
(Gallus_gallus:1,(((Homo_sapiens:1,Pan_troglodytes:1):1,Gorilla_gorilla:1):1,((Mus_musculus:1,Rattus_norvegicus:1):1,(Canis_lupus:1,Felis_catus:1):1):1):1);
```

This rooted, strictly bifurcating species tree enables reconciliation rooting.
Gene suffixes are absent because gene-tree tips are mapped to the parsed
`GENUS_SPECIES` labels. The same file is available
[`in the repository`](https://github.com/kfuku52/nwkit/blob/master/tests/data/rootcompare_species.nwk).

## Which methods `all` runs

`--methods all` is the default. It starts with the methods that need only the
input tree, then automatically adds methods whose required context is present.

| Condition | Methods added |
| --- | --- |
| Always | `midpoint`, `mad`, `mv` |
| `--outgroup` is supplied | `outgroup` |
| `--infile2` is supplied | `transfer` |
| `--species-tree` is supplied | `reconciliation` |
| Every tip parses to one of at least two species | Each configured `taxonomy:SOURCE` |
| `--taxid-tsv` is supplied | `taxonomy:ncbi`, even if species names cannot be parsed |

The default taxonomy sources are `ncbi,opentree,timetree`, and they are
evaluated independently rather than as a fallback chain. For labels such as
`Homo_sapiens_g1`, the default species parser extracts `Homo_sapiens`, so no
extra taxonomy option is needed. Use `--species-parser`, `--species-regex`, or
`--species-map-tsv` for other naming schemes.

To suppress automatic taxonomy queries, use:

```bash
nwkit rootcompare --exclude-methods taxonomy \
  --infile gene_tree.nwk --figure-out comparison.pdf
```

A single source can be excluded with a name such as
`--exclude-methods taxonomy:timetree`. A comma-separated explicit list, for
example `--methods midpoint,mad,mv`, disables automatic method expansion.

## Reading the PDF

- A filled marker means the method resolved an exact point within an edge or
  an exact node position.
- A hollow marker means the method selected an edge but did not define a
  position along that edge.
- All best positions are drawn when a method has a tie. Nearby markers are
  fanned apart and connected back to their positions with leader lines.
- Physically identical endpoint solutions are drawn once even if several
  incident edges describe them. Their equivalent split IDs remain available
  in the TSV.
- The legend reports the method and, when applicable, its score or the fact
  that only an edge was selected.

## Reading the TSV

Successful methods have one row per physically distinct best position. A
failed automatically selected method has one row with `status=failed` and
`num_best=0`, so unavailable taxonomy services or an inapplicable contextual
method do not erase the successful results.

Important column groups are:

| Purpose | Columns |
| --- | --- |
| Method outcome | `method`, `status`, `message`, `selection_basis`, `source` |
| Root split | `root_split_id`, `side_a_taxa`, `side_b_taxa`, side counts |
| Physical position | `position_kind`, `position_fraction_from_side_a`, `edge_length` |
| Ties and equivalence | `tie_index`, `num_best`, `is_canonical`, `num_equivalent_splits`, `equivalent_root_split_ids` |
| Objective details | `score_name`, `score`, `score_unit`, `num_evaluated_edges`, `tie_rule` |
| Reconciliation | `duplications`, `losses`, `duplication_cost`, `loss_cost` |

`position_kind` is `exact`, `node`, or `edge_unspecified`. For root transfer,
the reference root's two branch lengths define an exact fraction when both are
usable; otherwise the method reports only the selected edge.

With automatic `all`, individual method failures are recorded and the other
methods continue. With an explicit method list, any requested-method failure
stops the command, which helps catch misspecified targeted analyses.

## Layout and output safety

The PDF reuses nwkit's unrooted drawing machinery. `--unrooted-method auto`
uses equal-daylight layout through 2,000 displayed nodes and switches to the
linear-time equal-angle layout for larger trees. Set
`--unrooted-method equal-daylight` or `equal-angle` to override it.

The automatic width starts at 7.2 inches and expands with tip-label density up
to the PDF-safe 200-inch limit. `--tip-labels auto` hides tip labels above 200
tips; use `yes` or `no` to force the choice. `--figure-width`,
`--figure-height`, and `--font-size` provide explicit controls.
`--layout-report` writes resolved dimensions and marker or label collision
counts as JSON for automated checking.

The TSV, PDF, and optional layout report are staged as one output set before
replacing existing files. A rendering or write failure therefore does not
leave mismatched outputs. If every automatically selected method fails, the
failure TSV is still written and an existing PDF is left unchanged.

## References

- Tria, F.D.K.; Landan, G.; Dagan, T. (2017). [Phylogenetic rooting using minimal ancestor deviation](https://doi.org/10.1038/s41559-017-0193). *Nature Ecology & Evolution* 1:0193. Rooting method compared: minimal ancestor deviation.
- Mai, U.; Sayyari, E.; Mirarab, S. (2017). [Minimum variance rooting of phylogenetic trees and implications for species tree reconstruction](https://doi.org/10.1371/journal.pone.0182238). *PLOS ONE* 12:e0182238. Rooting method compared: minimum variance.
- Page, R.D.M. (1994). [Maps Between Trees and Cladistic Analysis of Historical Associations among Genes, Organisms, and Areas](https://doi.org/10.1093/sysbio/43.1.58). *Systematic Biology* 43:58–77. Background for the reconciliation rooting score.
- Schoch, C.L. et al. (2020). [NCBI Taxonomy: a comprehensive update on curation, resources and tools](https://doi.org/10.1093/database/baaa062). *Database* 2020:baaa062. Taxonomy source compared.
- Hinchliff, C.E. et al. (2015). [Synthesis of phylogeny and taxonomy into a comprehensive tree of life](https://doi.org/10.1073/pnas.1423041112). *Proceedings of the National Academy of Sciences* 112:12764–12769. Guide-tree source compared.
- Kumar, S. et al. (2022). [TimeTree 5: An Expanded Resource for Species Divergence Times](https://doi.org/10.1093/molbev/msac174). *Molecular Biology and Evolution* 39:msac174. Dated guide-tree source compared.
