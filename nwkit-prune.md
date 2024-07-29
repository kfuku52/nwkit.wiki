## Overview

`nwkit prune` removes specified tips (or leaves).

## Examples

### Command
```
nwkit prune --infile input.nwk --outfile output.nwk --invert_match no --pattern "B1|C2"
```

### input.nwk
```
(((A1:2.0,(B1:1.0,B2:1.0):1.0):1.0,(A2:1.0,C1:1.0):2.0):1.0,C2:4.0):0.25;
```
![image](https://github.com/user-attachments/assets/7161b2d1-f4c9-43d2-94d4-dad6b37dc00f)

### output.nwk
```
(((A1:2,B2:2)1:1,(A2:1,C1:1)1:2)1:1)1:0.25;
```
![image](https://github.com/user-attachments/assets/804a7914-654b-48bf-83f7-d8d475136794)
