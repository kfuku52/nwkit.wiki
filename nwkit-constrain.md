## Overview
`nwkit constrain` generates a species-tree-like Newick file for topological constraint. This is a function created to introduce species-tree-like constraints in phylogenetic trees where horizontal gene transfers involve (see [Fukushima & Pollock (2023)](https://www.nature.com/articles/s41559-022-01932-7)). However, this function should also be useful for a standard species tree inference because it can effectively limit the tree search space, if the rank classification is well-established and unequivocal in taxonomic monophyly.

## Generating a constrained tree using the rank information from NCBI Taxonomy

### Command
```
nwkit constrain --backbone ncbi --species_list gene_list.txt --rank family --outfile output.nwk
```

### gene_list.txt
Expected formats are `GENUS SPECIES`, `GENUS_SPECIES`, or `GENUS_SPECIES_OTHERINFO`. `OTHERINFO` is not used as a query for NCBI Taxonomy.
```
Arabidopsis_thaliana_AT1G45100.1
Arabidopsis_thaliana_AT3G10845.1
Arabidopsis_thaliana_AT3G48840.1
Arabidopsis_thaliana_AT5G41690.1
Capsella_grandiflora_1148s0001.1
Capsella_grandiflora_1148s0021.1
Capsella_grandiflora_17167s0002.1
Capsella_grandiflora_2542s0004.1
Cucumis_sativus_Contig197851_23401.1
Cucumis_sativus_Contig360531_24081.1
Cuscuta_campestris_OnAt_comp50825_c1_seq18
Cuscuta_campestris_OnAt_comp50825_c1_seq30
Cuscuta_harperi_Sdl_DN10258_c1_g1_i2
Cuscuta_obtusiflora_Seed_DN9727_c1_g5_i16
Cuscuta_pentagona_Cpent156902_cp75808_c2_seq10_2365m_f1
Cuscuta_pentagona_Sdl_DN8077_c0_g2_i12
Cuscuta_pentagona_Sdl_DN8134_c9_g1_i1
Cuscuta_rostrata_OnAt_comp51082_c0_seq17
Eutrema_salsugineum_10018369m
Eutrema_salsugineum_10018407m
Eutrema_salsugineum_10019472m
```

### output.nwk
```
((Cuscuta_campestris_OnAt_comp50825_c1_seq18,Cuscuta_campestris_OnAt_comp50825_c1_seq30,Cuscuta_harperi_Sdl_DN10258_c1_g1_i2,Cuscuta_obtusiflora_Seed_DN9727_c1_g5_i16,Cuscuta_pentagona_Cpent156902_cp75808_c2_seq10_2365m_f1,Cuscuta_pentagona_Sdl_DN8077_c0_g2_i12,Cuscuta_pentagona_Sdl_DN8134_c9_g1_i1,Cuscuta_rostrata_OnAt_comp51082_c0_seq17),((Cucumis_sativus_Contig197851_23401.1,Cucumis_sativus_Contig360531_24081.1),(Arabidopsis_thaliana_AT1G45100.1,Arabidopsis_thaliana_AT3G10845.1,Arabidopsis_thaliana_AT3G48840.1,Arabidopsis_thaliana_AT5G41690.1,Capsella_grandiflora_1148s0001.1,Capsella_grandiflora_1148s0021.1,Capsella_grandiflora_17167s0002.1,Capsella_grandiflora_2542s0004.1,Eutrema_salsugineum_10018369m,Eutrema_salsugineum_10018407m,Eutrema_salsugineum_10019472m)));
```
<img width="368" alt="image" src="https://user-images.githubusercontent.com/19270515/223749683-98f2a7c1-6f29-421a-a63d-03b88d3fb2f7.png">

### Adjusting the taxonomic resolution with --rank
In the above example, `--rank family` was specified. If this is changed to `--rank genus`, the output tree has a higher resolution because of the split of *Eutrema*, *Capsella*, and *Arabidopsis*.

<img width="337" alt="image" src="https://user-images.githubusercontent.com/19270515/223750710-92bf1cad-61ef-4b90-8954-f86d3cedf18d.png">
