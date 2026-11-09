## Overview
`nwkit root` places or transfers the tree root.

Available methods are `outgroup`, `transfer`, `mad`, `mv`, `midpoint`,
`taxonomy`, and `reconciliation`.

To compare all applicable methods before choosing one, see
[`nwkit rootcompare`](https://github.com/kfuku52/nwkit/wiki/nwkit-rootcompare).

Before a rooting method operates, a singleton root wrapper is removed and its branch length is added to the promoted child. This applies to midpoint, outgroup, MAD, MV, and taxonomy rooting, as well as the source supplied to `--method transfer`. It preserves pairwise tip distances and prevents the wrapper from being interpreted as an unnamed tip during rerooting. A wrapped one-tip input is likewise normalized to a direct leaf when the selected method supports a one-tip tree.

## 1. Outgroup rooting with a single tip label

Outgroup rooting places the root node at the midpoint of the branch specified by the user with tip label(s).

### Command
```
nwkit root --method outgroup --outgroup a --infile input.nwk --outfile output.nwk
```

### input.nwk
```
(((a:1,b:1):1,c:1):1,((d:1,e:1):1,f:1):1):0;
```
<img width="94" alt="Input tree before single-tip outgroup rooting" src="https://user-images.githubusercontent.com/19270515/224145035-b2b9df79-8059-4ab2-b2b2-4dd4be35cbef.png">

### output.nwk
```
(a:0.5,(b:1,(c:1,((d:1,e:1):1,f:1):2):1):0.5):0;
```
<img width="94" alt="Tree rooted with tip a as the outgroup" src="https://user-images.githubusercontent.com/19270515/224145096-053448db-339a-42b6-b260-c03f3df6b16e.png">

## 2. Outgroup rooting with multiple tip labels

### Command
```
nwkit root --method outgroup --outgroup a,b --infile input.nwk --outfile output.nwk
```
### input.nwk
```
(((a:1,b:1):1,c:1):1,((d:1,e:1):1,f:1):1):0;
```
<img width="94" alt="Input tree before multi-tip outgroup rooting" src="https://user-images.githubusercontent.com/19270515/224145035-b2b9df79-8059-4ab2-b2b2-4dd4be35cbef.png">

### output.nwk
```
((a:1,b:1):0.5,(c:1,((d:1,e:1):1,f:1):2):0.5):0;
```
<img width="97" alt="Tree rooted with the a-b clade as the outgroup" src="https://user-images.githubusercontent.com/19270515/224146079-bd8ad5c4-4d82-40c6-b120-bb091873b625.png">

## 3. Transferring the root position from one tree to another

`--infile` and `--infile2` do not have to be identical in topology, but the [bipartition](https://en.wikipedia.org/wiki/Split_(phylogenetics)) at the source root must occur in the target tree. The root position is transferred from `--infile2` to `--infile`; the target edge length comes from `--infile`, while the ratio between its two root-child lengths follows `--infile2` when that ratio is usable.

The default `--taxon-mode exact` requires identical tip sets. With `--taxon-mode intersection`, the source root split is projected onto shared tips. Transfer proceeds only if that projection defines a usable source split and exactly one target edge has the same projected split. If zero or multiple target edges qualify, the command stops instead of choosing an edge. Target-only tips are retained. A singleton wrapper around the rooted source is removed before its two-child root split is validated.

See [Tree matching and projected matches](https://github.com/kfuku52/nwkit/wiki/Tree-matching-and-projected-matches) for diagrams and the ambiguity rules.

### Command
```
nwkit root --method transfer --infile input1.nwk --infile2 input2.nwk --outfile output.nwk
```

For partial taxon overlap:

```
nwkit root --method transfer --taxon-mode intersection \
  --infile target.nwk --infile2 rooted_source.nwk --outfile rooted_target.nwk
```

### input1.nwk
```
(((a:1,b:1):1,c:1):1,((d:1,e:1):1,f:1):1):0;
```
<img width="78" alt="Target tree before root transfer" src="https://user-images.githubusercontent.com/19270515/224141349-47393b91-4599-4738-b9be-779e934311b9.png">

### input2.nwk
```
((((a:1,b:1):1,c:1):1,f:1):1,(d:3,e:3):1):0;
```
<img width="81" alt="Rooted source tree defining the transferred split" src="https://user-images.githubusercontent.com/19270515/224142149-12dd4b9a-f8c8-41c6-90b9-e97397a60fbd.png">

### output.nwk
```
((d:1,e:1):0.5,(f:1,(c:1,(b:1,a:1):1):2):0.5):0;
```
<img width="80" alt="Target tree after root transfer" src="https://user-images.githubusercontent.com/19270515/224142181-700e9ef7-4dd2-4f38-974f-35af5cbbad72.png">

## 4. MAD rooting (Minimal Ancestor Deviation)

MAD rooting is an outgroup-free method that determines the root position by minimizing the deviation of all pairwise midpoint root positions. It does not require prior knowledge of outgroup taxa. See [Tria et al. 2017, Nature Ecology & Evolution](https://doi.org/10.1038/s41559-017-0193) for details.

### Command
```
nwkit root --method mad --infile input.nwk --outfile output.nwk
```

### input.nwk
```
((A:1,B:2):1,(C:3,(D:1,E:2):1):1);
```

### output.nwk
```
((A:1,B:2):1.58461,(C:3,(D:1,E:2):1):0.415389);
```

The root is placed at the position that minimizes the ancestor deviation across all pairs of taxa. The MAD score is reported to stderr.

## 5. MV rooting (Minimum Variance)

MV rooting is an outgroup-free method that determines the root position by minimizing the variance of root-to-tip distances. It does not require prior knowledge of outgroup taxa. See [Mai, Sayyari & Mirarab 2017, PLoS ONE](https://doi.org/10.1371/journal.pone.0182238) for details.

### Command
```
nwkit root --method mv --infile input.nwk --outfile output.nwk
```

### input.nwk
```
((A:1,B:2):1,(C:3,(D:1,E:2):1):1);
```

### output.nwk
```
((C:3,(D:1,E:2):1):0.416667,(A:1,B:2):1.58333);
```

The root is placed at the position that minimizes the variance of root-to-tip distances across all taxa. MV rooting variance is reported to stderr.

For a two-tip tree, the two branch lengths written on either side of the input
root are treated as the two halves of one physical edge. MV places the new root
at the midpoint of their combined length. For example, `(A:1,B:3):7;` becomes
`(A:2,B:2):7;`: the `A`-to-`B` distance remains `4`, and the root stem length
`7` is retained. `rootcompare` reports this as one evaluated physical edge.

## 6. Midpoint rooting

Midpoint rooting places the root node at the midpoint of the longest path between two tips.

### Command
```
nwkit root --method midpoint --infile input.nwk --outfile output.nwk
```

### input.nwk
```
((((a:5,b:1):1,c:3):1,f:1):1,(d:1,e:1):1):0;
```
<img width="138" alt="Input tree before midpoint rooting" src="https://user-images.githubusercontent.com/19270515/224147187-aac8190f-7135-491d-9aa1-c211f4b4000c.png">

### output.nwk
```
(a:5,(b:1,(c:3,(f:1,(d:1,e:1):2):1):1):0):0;
```
![Tree rooted at the midpoint, with distance 5 from the blue root marker to both a and d](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/root-midpoint.svg)

The longest path, for example `a` to `d`, has length `10`. The new root is
distance `5` from either end. Here the midpoint coincides with an existing
node, so one of the two root-child branches has length `0`.

## 7. Taxonomy rooting

`--method taxonomy` derives a reference root split from external taxonomic or guide-tree sources and transfers that split onto `--infile`. Sources are tried in the order specified by `--taxonomy-source`. The default is `ncbi,opentree,timetree`.

When leaf taxids are inferred from tip labels, species-aware parsing expects `GENUS_SPECIES` or `GENUS_SPECIES_SUFFIX` by default. Fields after the species epithet are ignored when resolving species names. If your labels use another convention, provide `--species-regex`, choose another `--species-parser` preset, or provide `--species-map-tsv`. For `timetree` and `opentree`, repeated labels for the same species are allowed only when all such tips form a monophyletic clade in `--infile`.

This mode is strict. A source is accepted only when:

- the source-derived guide tree has exactly two children at the root
- the corresponding root [bipartition](https://en.wikipedia.org/wiki/Split_(phylogenetics)) exists in `--infile`

If a source fails these conditions, `nwkit root` tries the next source in `--taxonomy-source`. The command exits with an error only when all specified sources fail.

### Command
```
nwkit root --method taxonomy --infile input.nwk --outfile output.nwk
```

### input.nwk
```
((Arabidopsis_thaliana:1,Oryza_sativa:1):1,(Saccharomyces_cerevisiae:1,(Homo_sapiens:1,Pan_troglodytes:1):1):1);
```

### output.nwk
```
((Homo_sapiens:1,Pan_troglodytes:1):0.5,((Arabidopsis_thaliana:1,Oryza_sativa:1):2,Saccharomyces_cerevisiae:1):0.5)Root:0;
```

In this example, taxonomy rooting moves the root to the branch separating the animal clade (`Homo_sapiens`, `Pan_troglodytes`) from the remaining taxa.

### Optional inputs and cache control

- `--taxonomy-source` accepts a comma-separated source chain such as `ncbi,opentree,timetree`.
- `--taxid-tsv` can be used with the `ncbi` source to provide exact leaf-label-to-taxid mappings. The `leaf_name` column must match the leaf labels in `--infile` exactly.
- `--rank` limits the highest retained NCBI rank when building the NCBI-derived reference tree.
- `--download-dir` controls where the ETE4 NCBI taxonomy database is cached when the `ncbi` source is used. `inferred` stores files under `<outfile_dir>/downloads`, or `./downloads` when writing to standard output.

### Example with explicit NCBI taxids
```
nwkit root \
--method taxonomy \
--taxonomy-source ncbi \
--taxid-tsv taxid.tsv \
--rank no \
--download-dir ./shared_downloads \
--infile input.nwk \
--outfile output.nwk
```

### Rooting with VertLife

Select the pinned amphibian consensus as a taxonomy-rooting source.

```bash
nwkit root --method taxonomy --taxonomy-source vertlife \
  --vertlife-dataset amphibians-2018-consensus \
  --infile amphibian_gene.nwk --outfile amphibian_gene.rooted.nwk
```

NWKIT prunes the reference to the matched species and uses its root split to
locate the corresponding input edge. At least two species must match.
Multiple tips for one species must occupy one side of an edge in the
unrooted input topology. If some tips are unmatched, the resolved split must
identify a unique edge. Branch lengths remain on the input tree's scale.

Include `vertlife` explicitly in the source chain to enable it. The default
chain remains `ncbi,opentree,timetree`. The cache can be shared via
`--download-dir`, and `--vertlife-file` accepts a checksum-verified copy.
[VertLife guide](https://github.com/kfuku52/nwkit/blob/master/docs/guides/VERTLIFE.md)

## 8. Reconciliation-assisted gene-tree rooting

`--method reconciliation` evaluates every physical edge of a fully
bifurcating gene tree and selects the root that minimizes the weighted sum of
LCA-reconciliation duplications and implied losses. The calculation is
performed directly by nwkit and does not require Notung or another external
reconciliation program.

### Command

```bash
nwkit root --method reconciliation \
  --infile gene_tree.nwk \
  --species-tree species_tree.nwk \
  --duplication-cost 1 \
  --loss-cost 1 \
  --outfile rooted_gene_tree.nwk
```

The species tree must be rooted and strictly bifurcating. Every gene tip must
map to one of its tips through `--species-parser`, `--species-regex`, or
`--species-map-tsv`. Losses are counted on topological species-tree edges;
branch lengths do not affect the score. Both costs must be non-negative and at
least one must be positive.

Equally optimal edges are resolved deterministically from the gene-tip labels
and topology. A top-level singleton wrapper in the gene tree is collapsed
before rooting, with its root-stem length preserved. Non-binary internal
topology is rejected.

## Annotation preservation during rerooting

Every rooting method keeps support values, internal names, and NHX properties
attached to their original unrooted branch splits rather than to traversal
positions. This applies to `midpoint`, `outgroup`, `mad`, `mv`,
`reconciliation`, `taxonomy`, and `transfer` rooting.

A bifurcating root represents one unrooted edge as two root-child branches.
NWKIT resolves that representation deterministically when the root moves. See
[Tree matching and projected matches](https://github.com/kfuku52/nwkit/wiki/Tree-matching-and-projected-matches#bifurcating-root-edges-and-value-resolution)
for the corresponding transfer and composition rules.

## Custom species parsing
```
nwkit root --method taxonomy --infile input.nwk --outfile output.nwk \
  --species-regex '^([A-Za-z]+)\.([A-Za-z]+)\|'
```

## References

- Tria, F.D.K.; Landan, G.; Dagan, T. (2017). [Phylogenetic rooting using minimal ancestor deviation](https://doi.org/10.1038/s41559-017-0193). *Nature Ecology & Evolution* 1:0193. Method: minimal ancestor deviation rooting.
- Mai, U.; Sayyari, E.; Mirarab, S. (2017). [Minimum variance rooting of phylogenetic trees and implications for species tree reconstruction](https://doi.org/10.1371/journal.pone.0182238). *PLOS ONE* 12:e0182238. Method: minimum variance rooting.
- Page, R.D.M. (1994). [Maps Between Trees and Cladistic Analysis of Historical Associations among Genes, Organisms, and Areas](https://doi.org/10.1093/sysbio/43.1.58). *Systematic Biology* 43:58–77. Methodological background for reconciliation-based rooting.
- Schoch, C.L. et al. (2020). [NCBI Taxonomy: a comprehensive update on curation, resources and tools](https://doi.org/10.1093/database/baaa062). *Database* 2020:baaa062. Data source for taxonomy-guided rooting.
- Hinchliff, C.E. et al. (2015). [Synthesis of phylogeny and taxonomy into a comprehensive tree of life](https://doi.org/10.1073/pnas.1423041112). *Proceedings of the National Academy of Sciences* 112:12764–12769. Data source: the Open Tree of Life synthesis.
- Kumar, S. et al. (2022). [TimeTree 5: An Expanded Resource for Species Divergence Times](https://doi.org/10.1093/molbev/msac174). *Molecular Biology and Evolution* 39:msac174. Data source: species divergence times and guide trees.
