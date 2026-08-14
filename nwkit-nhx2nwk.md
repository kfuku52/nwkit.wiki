## Overview

`nwkit nhx2nwk` converts an NHX tree to ordinary Newick and can copy one NHX
property into node labels. See the
[Newick format overview](https://en.wikipedia.org/wiki/Newick_format) for the
underlying tree syntax.

```bash
nwkit nhx2nwk \
  --infile input.nhx \
  --node-label S \
  --outfile output.nwk
```

Example `input.nhx`:

```text
(A:1[&&NHX:S=Species_A:D=N],B:2[&&NHX:S=Species_B:D=N])n1:0[&&NHX:S=ancestor:D=N];
```

Example `output.nwk`:

```text
(A:1,B:2)ancestor:0;
```

The NHX annotations are removed, and the root's `S` property becomes its
Newick node label. Leaf labels remain `A` and `B`.
