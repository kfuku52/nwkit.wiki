## Overview
`nwkit constrain` generates a species-tree-like Newick file for topological constraint. This is a function created to introduce species-tree-like constraints in phylogenetic trees where horizontal gene transfers involve (see [Fukushima & Pollock (2023)](https://www.nature.com/articles/s41559-022-01932-7)). However, this function should also be useful for a standard species tree inference because it can effectively limit the tree search space, if the rank classification is well-established and unequivocal in taxonomic monophyly.

For species-aware matching, leaf labels may be written as `GENUS SPECIES`, `GENUS_SPECIES`, or `GENUS_SPECIES_SUFFIX`. Only the genus and species fields are used for taxonomic lookup; any remaining suffix is preserved in the output but ignored during species-name parsing.

## 1. Generating a constrained tree using the rank information from NCBI Taxonomy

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

## 2. Generating a constrained tree using a user-provided species tree

### Command
```
nwkit constrain --infile user_tree.nwk --species_list gene_list.txt --backbone user --outfile output.nwk
```

### gene_list.txt
```
Ailuropoda_melanoleuca__EF196663.1
Ailuropoda_melanoleuca__MH102403.1
Ailuropoda_melanoleuca__NC_009492.1
Arctodus_simus__NC_011116.1
Arctotherium_sp.__NC_030174.1
Helarctos_malayanus__EF196664.1
Homo_sapiens__NC_012920.1
Melursus_ursinus__EF196662.1
Melursus_ursinus__MH880816.1
Melursus_ursinus__MH910095.1
Melursus_ursinus__MH931229.1
Tremarctos_ornatus__EF196665.1
Tremarctos_ornatus__MW556430.1
Ursus_americanus__AF303109.1
Ursus_americanus__JX196366.1
Ursus_arctos__GU573486.1
Ursus_arctos__GU573489.1
Ursus_arctos__GU573491.1
Ursus_arctos__HQ685912.1
Ursus_arctos__JX196369.1
Ursus_arctos__KX641317.1
Ursus_arctos__KX641319.1
Ursus_arctos__KX641328.1
Ursus_arctos__KX641336.1
Ursus_arctos__MG066702.1
Ursus_arctos__NC_003427.1
Ursus_arctos_isabellinus__MG066705.1
Ursus_arctos_isabellinus__MW257206.1
Ursus_arctos_pruinosus__MG066703.1
Ursus_kudarensis_kudarensis__MW491934.1
Ursus_maritimus__GU573485.1
Ursus_maritimus__JX196386.1
Ursus_maritimus__JX196392.1
Ursus_maritimus__NC_003428.1
Ursus_spelaeus__EU327344.1
Ursus_spelaeus__NC_011112.1
Ursus_thibetanus__EF196661.1
Ursus_thibetanus__KT964290.1
Ursus_thibetanus__MG066704.2
Ursus_thibetanus_formosanus__EF076773.1
Ursus_thibetanus_laniger__MH281753.1
Ursus_thibetanus_laniger__MN935768.1
Ursus_thibetanus_mupinensis__DQ402478.1
Ursus_thibetanus_thibetanus__EF587265.1
Ursus_thibetanus_ussuricus__EF667005.1
Ursus_thibetanus_ussuricus__EF681884.1
```

### user_tree.nwk
```
(((((Ursus_maritimus,Ursus_arctos),Ursus_spelaeus),Ursus_americanus),Ailuropoda_melanoleuca,Arctodus_simus,Arctotherium_sp.,Helarctos_malayanus,Melursus_ursinus,Tremarctos_ornatus,Ursus_kudarensis,Ursus_thibetanus),Homo_sapiens);
```
<img width="210" alt="image" src="https://user-images.githubusercontent.com/19270515/223767405-e3bff623-0bd6-42c5-83cb-636c1a37f6ed.png">

### output.nwk
```
((((((Ursus_maritimus__GU573485.1,Ursus_maritimus__JX196386.1,Ursus_maritimus__JX196392.1,Ursus_maritimus__NC_003428.1),(Ursus_arctos__GU573486.1,Ursus_arctos__GU573489.1,Ursus_arctos__GU573491.1,Ursus_arctos__HQ685912.1,Ursus_arctos__JX196369.1,Ursus_arctos__KX641317.1,Ursus_arctos__KX641319.1,Ursus_arctos__KX641328.1,Ursus_arctos__KX641336.1,Ursus_arctos__MG066702.1,Ursus_arctos__NC_003427.1,Ursus_arctos_isabellinus__MG066705.1,Ursus_arctos_isabellinus__MW257206.1,Ursus_arctos_pruinosus__MG066703.1)),(Ursus_spelaeus__EU327344.1,Ursus_spelaeus__NC_011112.1)),(Ursus_americanus__AF303109.1,Ursus_americanus__JX196366.1)),(Ailuropoda_melanoleuca__EF196663.1,Ailuropoda_melanoleuca__MH102403.1,Ailuropoda_melanoleuca__NC_009492.1),Arctodus_simus__NC_011116.1,Arctotherium_sp.__NC_030174.1,Helarctos_malayanus__EF196664.1,(Melursus_ursinus__EF196662.1,Melursus_ursinus__MH880816.1,Melursus_ursinus__MH910095.1,Melursus_ursinus__MH931229.1),(Tremarctos_ornatus__EF196665.1,Tremarctos_ornatus__MW556430.1),Ursus_kudarensis_kudarensis__MW491934.1,(Ursus_thibetanus__EF196661.1,Ursus_thibetanus__KT964290.1,Ursus_thibetanus__MG066704.2,Ursus_thibetanus_formosanus__EF076773.1,Ursus_thibetanus_laniger__MH281753.1,Ursus_thibetanus_laniger__MN935768.1,Ursus_thibetanus_mupinensis__DQ402478.1,Ursus_thibetanus_thibetanus__EF587265.1,Ursus_thibetanus_ussuricus__EF667005.1,Ursus_thibetanus_ussuricus__EF681884.1)),Homo_sapiens__NC_012920.1);
```
<img width="442" alt="image" src="https://user-images.githubusercontent.com/19270515/223768270-d99af348-f005-46c7-a798-9d6c5884d3a3.png">

## Combining NCBI Taxonomy and user-provided tree to improve phylogenetic resolution
In the above example, `--backbone user` was specified. By specifying `--backbone ncbi_user` instead (and combined with `--rank`), multifurcations may be resolved by additionally introducing the rank information in NCBI Taxonomy.
