## Overview
`nwkit subtree` generates a subtree Newick file. The position of the subtree can be specified by the most recent common ancestor of two tip names. With `--orthogroup yes`, NWKIT extracts orthogroup(s) containing all seed genes specified by `--left_leaf` & `--right_leaf` or by `--leaves`.

## Examples

### Command
```
nwkit subtree --left_leaf a --right_leaf c --infile input.nwk --outfile output.nwk
```

### input.nwk
```
(((a:1,b:1):1,c:1):1,((d:1,e:1),f:1):1):0;
```
<img width="80" alt="image" src="https://user-images.githubusercontent.com/19270515/224156098-edd6af67-601b-433d-940d-ffe6f457cdf5.png">

### output.nwk
```
((a:1,b:1):1,c:1):1;
```
<img width="77" alt="image" src="https://user-images.githubusercontent.com/19270515/224156057-22294e1f-f8e2-446a-90a7-8cf66bc3a1f3.png">

