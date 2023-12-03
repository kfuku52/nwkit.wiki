## Overview
`nwkit mark` adds texts to node labels by identifying the targets with a leaf name regex. This function is useful, for example, when specifying the foreground branch to run [PAML](https://github.com/abacus-gene/paml)'s `codeml` analysis with the two-ratio mode (with `--insert_txt "#1"`) and to run [HyPhy](https://github.com/veg/hyphy)'s RELAX analysis (with `--insert_txt "{Foreground}"`).

## Examples

### Command
```
nwkit mark --infile input.nwk --pattern "A.*|B.*" --insert_txt "#1" --target clade --target_only_clade yes --outfile output.nwk
```

### input.nwk
```
(((A1:2.0,(B1:1.0,B2:1.0):1.0):1.0,(A2:1.0,C1:1.0):2.0):1.0,C2:4.0):0.25;
```

### output.nwk
```
(((A1#1:2,(B1#1:1,B2#1:1)#1:1)#1:1,(A2#1:1,C1:1):2):1,C2:4):0.25;
```

## Target specification
<img width="660" alt="image" src="https://github.com/kfuku52/nwkit/assets/19270515/776431bd-a97d-4f2f-9b13-13d0d69d1669">

