## Overview

`nwkit info` prints a human-readable summary of one input tree, including size, total branch length, structural conditions, and parsed species names.

By default, species counts are derived from leaf labels that follow `GENUS_SPECIES` or `GENUS_SPECIES_SUFFIX`. If your tree uses a different convention, provide `--species-regex`, choose another `--species-parser` preset, or provide `--species-map-tsv`. When a custom regex contains capture groups, non-empty captured groups are joined with underscores.

## Examples

### Command
```
nwkit info --infile input.nwk
```

### input.nwk
```
((((((Danio_rerio_ENSDARG00000099521:0.487004,(Danio_rerio_ENSDARG00000099418:1e-06,Danio_rerio_ENSDARG00000103943:0.000889)n7:0.431913)n6:0.257627,Danio_rerio_ENSDARG00000102549:0.777339)n5:0.075529,((((Danio_rerio_ENSDARG00000100925:1e-06,Danio_rerio_ENSDARG00000102489:0.001572)n11:0.534811,(Danio_rerio_ENSDARG00000103401:0.000319,Danio_rerio_ENSDARG00000089651:1e-06)n12:0.522245)n10:0.125951,(Danio_rerio_ENSDARG00000105300:0.449822,((Danio_rerio_ENSDARG00000100234:0.002427,Danio_rerio_ENSDARG00000099710:0.001343)n15:0.387586,Danio_rerio_ENSDARG00000103841:0.405965)n14:0.098549)n13:0.110601)n9:0.615062,((((((Danio_rerio_ENSDARG00000101505:1e-06,Danio_rerio_ENSDARG00000105157:0.001564)n21:0.359105,(Danio_rerio_ENSDARG00000102112:1e-06,Danio_rerio_ENSDARG00000101795:0.004604)n22:0.357884)n20:0.054209,Danio_rerio_ENSDARG00000102429:0.463278)n19:0.035075,Gadus_morhua_ENSGMOG00000001470:0.422558)n18:0.05473,Danio_rerio_ENSDARG00000098779:0.38942)n17:0.169932,((Danio_rerio_ENSDARG00000104067:0.001974,Danio_rerio_ENSDARG00000104855:0.007683)n24:0.519938,(Danio_rerio_ENSDARG00000100303:0.0028,Danio_rerio_ENSDARG00000098323:1e-06)n25:0.593412)n23:0.160459)n16:0.742952)n8:0.532705)n4:0.055957,(Danio_rerio_ENSDARG00000103249:0.451966,Danio_rerio_ENSDARG00000088493:0.481649)n26:0.168137)n3:0.16289,Danio_rerio_ENSDARG00000100798:0.835645)n2:0.299861,((Xenopus_tropicalis_ENSXETG00000031149:0.28136,Xenopus_tropicalis_ENSXETG00000002021:0.286106)n28:0.474669,Xenopus_tropicalis_ENSXETG00000031094:0.716477)n27:0.299861)n1:0;
```

### Standard output
```
Tree file PATH: /Users/kf/data/input.nwk
Tree length: 14.675419999999999
Number of leaves: 29
Number of nodes: 57
Number of singleton nodes: 0
Number of multifurcation nodes: 0
Number of nodes with zero branch length: 0
Number of nodes with negative branch length: 0
Number of species in the leaf name convention of GENUS_SPECIES_GENEID: 3
Species names: Danio_rerio, Gadus_morhua, Xenopus_tropicalis
```

## Custom species parsing
```
nwkit info --infile input.nwk \
  --species-regex '^([A-Za-z]+)\.([A-Za-z]+)\|'
```

With labels such as `Homo.sapiens|GENE1`, this reports species names such as `Homo_sapiens`.
