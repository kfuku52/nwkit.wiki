## Overview
`nwkit root` places or transfers the tree root.

## 1. Outgroup rooting with a single tip label

### Command
```

```



## 2. Outgroup rooting with multiple tip labels

### Command
```

```


## 3. Transferring the root position from one tree to another

`--infile` and `--infile2` do not have to be identical in tree topology, but the [bipartition](https://en.wikipedia.org/wiki/Split_(phylogenetics)) of the branch where the root is placed should be the same.

### Command
```
nwkit root --method transfer --infile input1.nwk --infile2 input2.nwk --outfile output.nwk
```

### input1.nwk
```

```

### input2.nwk
```

```

### output.nwk
```

```

## 4. Midpoint rooting

### Command
```

```

### input.nwk
```

```

### output.nwk
```

```

