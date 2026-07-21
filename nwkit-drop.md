## Overview
`nwkit drop` removes selected node or branch values while retaining the tree topology.

- `--name yes` drops node labels
- `--support yes` drops support values
- `--length yes` drops branch lengths

`--target all|root|leaf|intnode` restricts the operation to the requested node class.

`--fill` replaces selected values with a specified string or number instead of leaving them empty.

## Examples

### 1. Drop internal node names

#### Command
```
nwkit drop --infile input.nwk --target intnode --name yes --outfile output.nwk
```

#### input.nwk
```
((((((Danio_rerio_ENSDARG00000099521:0.487004,(Danio_rerio_ENSDARG00000099418:1e-06,Danio_rerio_ENSDARG00000103943:0.000889)n7:0.431913)n6:0.257627,Danio_rerio_ENSDARG00000102549:0.777339)n5:0.075529,((((Danio_rerio_ENSDARG00000100925:1e-06,Danio_rerio_ENSDARG00000102489:0.001572)n11:0.534811,(Danio_rerio_ENSDARG00000103401:0.000319,Danio_rerio_ENSDARG00000089651:1e-06)n12:0.522245)n10:0.125951,(Danio_rerio_ENSDARG00000105300:0.449822,((Danio_rerio_ENSDARG00000100234:0.002427,Danio_rerio_ENSDARG00000099710:0.001343)n15:0.387586,Danio_rerio_ENSDARG00000103841:0.405965)n14:0.098549)n13:0.110601)n9:0.615062,((((((Danio_rerio_ENSDARG00000101505:1e-06,Danio_rerio_ENSDARG00000105157:0.001564)n21:0.359105,(Danio_rerio_ENSDARG00000102112:1e-06,Danio_rerio_ENSDARG00000101795:0.004604)n22:0.357884)n20:0.054209,Danio_rerio_ENSDARG00000102429:0.463278)n19:0.035075,Gadus_morhua_ENSGMOG00000001470:0.422558)n18:0.05473,Danio_rerio_ENSDARG00000098779:0.38942)n17:0.169932,((Danio_rerio_ENSDARG00000104067:0.001974,Danio_rerio_ENSDARG00000104855:0.007683)n24:0.519938,(Danio_rerio_ENSDARG00000100303:0.0028,Danio_rerio_ENSDARG00000098323:1e-06)n25:0.593412)n23:0.160459)n16:0.742952)n8:0.532705)n4:0.055957,(Danio_rerio_ENSDARG00000103249:0.451966,Danio_rerio_ENSDARG00000088493:0.481649)n26:0.168137)n3:0.16289,Danio_rerio_ENSDARG00000100798:0.835645)n2:0.299861,((Xenopus_tropicalis_ENSXETG00000031149:0.28136,Xenopus_tropicalis_ENSXETG00000002021:0.286106)n28:0.474669,Xenopus_tropicalis_ENSXETG00000031094:0.716477)n27:0.299861)n1:0;
```
![image](https://user-images.githubusercontent.com/19270515/224086750-5eabd304-954d-4b5f-b4f7-f78b484b22ad.png)

#### output.nwk
```
((((((Danio_rerio_ENSDARG00000099521:0.487004,(Danio_rerio_ENSDARG00000099418:1e-06,Danio_rerio_ENSDARG00000103943:0.000889):0.431913):0.257627,Danio_rerio_ENSDARG00000102549:0.777339):0.075529,((((Danio_rerio_ENSDARG00000100925:1e-06,Danio_rerio_ENSDARG00000102489:0.001572):0.534811,(Danio_rerio_ENSDARG00000103401:0.000319,Danio_rerio_ENSDARG00000089651:1e-06):0.522245):0.125951,(Danio_rerio_ENSDARG00000105300:0.449822,((Danio_rerio_ENSDARG00000100234:0.002427,Danio_rerio_ENSDARG00000099710:0.001343):0.387586,Danio_rerio_ENSDARG00000103841:0.405965):0.098549):0.110601):0.615062,((((((Danio_rerio_ENSDARG00000101505:1e-06,Danio_rerio_ENSDARG00000105157:0.001564):0.359105,(Danio_rerio_ENSDARG00000102112:1e-06,Danio_rerio_ENSDARG00000101795:0.004604):0.357884):0.054209,Danio_rerio_ENSDARG00000102429:0.463278):0.035075,Gadus_morhua_ENSGMOG00000001470:0.422558):0.05473,Danio_rerio_ENSDARG00000098779:0.38942):0.169932,((Danio_rerio_ENSDARG00000104067:0.001974,Danio_rerio_ENSDARG00000104855:0.007683):0.519938,(Danio_rerio_ENSDARG00000100303:0.0028,Danio_rerio_ENSDARG00000098323:1e-06):0.593412):0.160459):0.742952):0.532705):0.055957,(Danio_rerio_ENSDARG00000103249:0.451966,Danio_rerio_ENSDARG00000088493:0.481649):0.168137):0.16289,Danio_rerio_ENSDARG00000100798:0.835645):0.299861,((Xenopus_tropicalis_ENSXETG00000031149:0.28136,Xenopus_tropicalis_ENSXETG00000002021:0.286106):0.474669,Xenopus_tropicalis_ENSXETG00000031094:0.716477):0.299861):0;
```
![image](https://user-images.githubusercontent.com/19270515/224086861-8fb3f761-b007-4563-b34c-59bbef308226.png)

Internal node labels (`n1`-`n28`) are removed while leaf names and branch lengths are preserved.

### 2. Drop leaf names with --fill

The `--fill` option replaces the dropped values with a specified string.

#### Command
```
nwkit drop --infile input.nwk --target leaf --name yes --fill unknown --outfile output.nwk
```

#### input.nwk
```
((A:1,B:1)AB:1,(C:1,D:1)CD:1)root;
```

#### output.nwk
```
((unknown:1,unknown:1)AB:1,(unknown:1,unknown:1)CD:1)root:0;
```

All leaf names are replaced with `unknown`. Internal node names (`AB`, `CD`, `root`) are preserved.
