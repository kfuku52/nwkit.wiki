## Overview
`nwkit sanitize` eliminates non-standard Newick flavors and standardizes the format.

## Examples

In this example, the tree does not superficially change, but a singleton branch is collapsed, and quotations are introduced to the tip labels.

### Command
```
nwkit sanitize --name_quote single --infile input.nwk --outfile output.nwk
```

### input.nwk
```
((((a:1,b:1):1):1,c:1):1,((d:1,e:1),f:1):1):0;
```
<img width="106" alt="image" src="https://user-images.githubusercontent.com/19270515/224152238-92662168-4a55-4c46-9333-1cf15d7f53f3.png">

### output.nwk
```
(('c':1,('a':1,'b':1):2):1,(('d':1,'e':1):1,'f':1):1):0;
```
<img width="106" alt="image" src="https://user-images.githubusercontent.com/19270515/224152238-92662168-4a55-4c46-9333-1cf15d7f53f3.png">
