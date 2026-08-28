## Overview

`nwkit prune` removes leaves selected by a regular expression (`--pattern`). With `--invert-match yes`, unmatched leaves are removed instead, so only matched leaves are kept.

Pruning can create internal nodes with only one child. These singleton nodes, including the root, are collapsed before output, and adjoining branch lengths are summed. If only one tip remains, it is written directly (for example, `A:4;`) rather than inside a singleton root wrapper.

## Examples

### 1. Remove tips matching a pattern

#### Command
```
nwkit prune --infile input.nwk --outfile output.nwk --pattern "B1|C2"
```

#### input.nwk
```
(((A1:2.0,(B1:1.0,B2:1.0):1.0):1.0,(A2:1.0,C1:1.0):2.0):1.0,C2:4.0):0.25;
```
![Input tree before pruning](https://github.com/user-attachments/assets/7161b2d1-f4c9-43d2-94d4-dad6b37dc00f)

#### output.nwk
```
(((A1:2,B2:2)1:1,(A2:1,C1:1)1:2)1:1)1:0.25;
```
![Tree after pruning tips B1 and C2](https://github.com/user-attachments/assets/804a7914-654b-48bf-83f7-d8d475136794)

Tips `B1` and `C2` are removed. The remaining tips and branch lengths are preserved.

### 2. Keep only matching leaves with `--invert-match`

With `--invert-match yes`, leaves that do **not** match the pattern are removed, effectively keeping only the matched leaves.

#### Command
```
nwkit prune --infile input.nwk --outfile output.nwk --pattern "A.*|B.*" --invert-match yes
```

#### input.nwk
```
(((A1:2.0,(B1:1.0,B2:1.0):1.0):1.0,(A2:1.0,C1:1.0):2.0):1.0,C2:4.0):0.25;
```

#### output.nwk
```
(((A1:2,(B1:1,B2:1)1:1)1:1,A2:3)1:1)1:0.25;
```

Tips `C1` and `C2` are removed because they do not match the pattern `A.*|B.*`. Only tips whose names start with `A` or `B` are kept.
