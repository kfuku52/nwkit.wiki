## Overview
`nwkit sanitize` eliminates non-standard Newick flavors and standardizes the format. It performs two operations:

- **Singleton removal** (`--remove_singleton yes`, default): Collapses singleton nodes (internal nodes with only one child). The branch lengths of the singleton and its child are summed.
- **Name quoting** (`--name_quote`): Adds quote characters around leaf names. Options: `single`, `double`, or `no` (default).

## Examples

### 1. Remove singleton and add single quotes

In this example, the singleton node between `(a,b)` and the root is collapsed, and single quotation marks are introduced to the tip labels.

#### Command
```
nwkit sanitize --name_quote single --infile input.nwk --outfile output.nwk
```

#### input.nwk
```
((((a:1,b:1):1):1,c:1):1,((d:1,e:1),f:1):1):0;
```
<img width="106" alt="image" src="https://user-images.githubusercontent.com/19270515/224152238-92662168-4a55-4c46-9333-1cf15d7f53f3.png">

#### output.nwk
```
(('c':1,('a':1,'b':1):2):1,(('d':1,'e':1):1,'f':1):1):0;
```
<img width="106" alt="image" src="https://user-images.githubusercontent.com/19270515/224152238-92662168-4a55-4c46-9333-1cf15d7f53f3.png">

The singleton `((a:1,b:1):1):1` is collapsed and its branch lengths are summed (`1+1=2`), resulting in `('a':1,'b':1):2`.

### 2. Add double quotes without singleton removal

#### Command
```
nwkit sanitize --name_quote double --remove_singleton no --infile input.nwk --outfile output.nwk
```

This adds double quotes around leaf names while preserving singleton nodes.
