## Overview
`nwkit printlabel` searches and prints node labels. The search range can be limited with the `--target` option.

## Examples

### Command
```
nwkit printlabel --infile input.nwk --pattern Populus_trichocarpa_.*
```

### input.nwk
```
(((((Cephalotus_follicularis_Cfol-v3-04540:0.164307,(Populus_trichocarpa_Potri.008G189000.1:0.09287,Populus_trichocarpa_Potri.010G042400.3:0.052659)n75:0.121871)n78:1e-06,Arabidopsis_thaliana_AT1G23420.1:0.256958)n81:0.175591,Oryza_sativa_LOC-Os07g38410.1:0.50575)n84:0.346043,((Arabidopsis_thaliana_AT2G26580.1:0.101605,((Cephalotus_follicularis_Cfol-v3-04239:0.229394,Cephalotus_follicularis_Cfol-v3-25951:0.057497)n90:0.023987,(Populus_trichocarpa_Potri.006G067800.1:0.022676,Populus_trichocarpa_Potri.018G129800.1:0.036573)n93:0.03899)n96:0.037252)n99:0.151886,(((Cephalotus_follicularis_Cfol-v3-07401:0.123537,Populus_trichocarpa_Potri.016G067300.2:0.266657)n105:0.129157,(Oryza_sativa_LOC-Os03g44710.2:0.143862,Oryza_sativa_LOC-Os12g42610.1:0.189098)n108:0.169404)n111:0.083281,(Oryza_sativa_LOC-Os07g06620.2:0.595599,((Populus_trichocarpa_Potri.001G214700.2:0.11244,Populus_trichocarpa_Potri.009G000100.1:0.237723)n117:0.200465,Arabidopsis_thaliana_AT1G08465.1:0.237149)n120:0.013353)n123:0.021313)n115:0.100647)n103:0.098343)n88:0.050338,((((Oryza_sativa_LOC-Os02g42950.1:0.108866,Oryza_sativa_LOC-Os04g45330.1:0.115914)n33:0.096243,Oryza_sativa_LOC-Os10g36420.1:0.264804)n36:0.161537,(((Cephalotus_follicularis_Cfol-v3-15267:0.083041,(Populus_trichocarpa_Potri.002G145100.1:0.051013,Populus_trichocarpa_Potri.014G066700.1:0.048684)n39:0.03858)n42:0.058161,(Cephalotus_follicularis_Cfol-v3-19081:0.066738,(Populus_trichocarpa_Potri.001G120200.1:0.057203,Populus_trichocarpa_Potri.003G112800.1:0.021102)n45:0.038314)n48:0.090719)n51:0.045401,(Arabidopsis_thaliana_AT2G45190.1:0.15491,Arabidopsis_thaliana_AT4G00180.1:0.256491)n54:0.050042)n57:0.092595)n60:0.030363,(((Cephalotus_follicularis_Cfol-v3-28822:0.063825,Populus_trichocarpa_Potri.008G097800.1:0.226581)n63:0.078393,Arabidopsis_thaliana_AT1G69180.1:0.265871)n66:0.067694,Oryza_sativa_LOC-Os03g11600.1:0.330355)n69:0.496564)n72:0.050338)n214:0;
```
<img width="280" alt="image" src="https://user-images.githubusercontent.com/19270515/224105216-239f2517-8b8f-4171-8272-b1374154ab64.png">

### stdout
```
Populus_trichocarpa_Potri.008G097800.1
Populus_trichocarpa_Potri.008G189000.1
Populus_trichocarpa_Potri.010G042400.3
Populus_trichocarpa_Potri.006G067800.1
Populus_trichocarpa_Potri.018G129800.1
Populus_trichocarpa_Potri.016G067300.2
Populus_trichocarpa_Potri.001G214700.2
Populus_trichocarpa_Potri.009G000100.1
Populus_trichocarpa_Potri.002G145100.1
Populus_trichocarpa_Potri.014G066700.1
Populus_trichocarpa_Potri.001G120200.1
Populus_trichocarpa_Potri.003G112800.1
```

### Printing sister node labels
In the above example, `--pattern Populus_trichocarpa_.*` identified all *Populus trichocarpa* genes. By adding `--sister yes` to the above command, `nwkit printlabel` prints the sisters of the *Populus trichocarpa* genes.

```
Cephalotus_follicularis_Cfol-v3-28822
Populus_trichocarpa_Potri.010G042400.3
Populus_trichocarpa_Potri.008G189000.1
Populus_trichocarpa_Potri.018G129800.1
Populus_trichocarpa_Potri.006G067800.1
Cephalotus_follicularis_Cfol-v3-07401
Populus_trichocarpa_Potri.009G000100.1
Populus_trichocarpa_Potri.001G214700.2
Populus_trichocarpa_Potri.014G066700.1
Populus_trichocarpa_Potri.002G145100.1
Populus_trichocarpa_Potri.003G112800.1
Populus_trichocarpa_Potri.001G120200.1
```