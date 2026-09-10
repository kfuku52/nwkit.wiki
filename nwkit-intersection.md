## Overview

`nwkit intersection` drops non-overlapping leaves/sequences between two trees or between a tree and an alignment.

Each tree input must have unique, non-empty tip labels. Quoted labels containing
only whitespace are considered empty and are rejected.

Before writing the restricted tree, singleton internal nodes are collapsed, including a singleton root and a root wrapper around a single retained tip. The adjoining branch lengths are summed so that distances among retained tips are preserved. A one-tip result is written directly, for example `A:4;`, rather than as `(A:4);`.

## 1. Taking the intersection between two trees

### Command
```
nwkit intersection --infile input1.nwk --infile2 input2.nwk --outfile output.nwk
```

### input1.nwk
```
(((A:1,B:1):1,(C:1,D:1):1):1,(E:1,F:1):1):0;
```
![First input tree](https://user-images.githubusercontent.com/19270515/224093475-bade6d45-770b-4ea5-9ab6-765643b380f9.png)

### input2.nwk
```
(((A:1,B:1):1,C:1):1,G:1):0;
```
![Second input tree](https://user-images.githubusercontent.com/19270515/224093650-7caf3077-815f-483f-9c62-5d21697c6ed1.png)

### output.nwk
```
((A:1,B:1):1,C:2):1;
```
![Tree restricted to tips shared by both inputs](https://user-images.githubusercontent.com/19270515/224093949-e041a1f9-6221-451a-a40c-071b193fff87.png)

## 2. Taking the intersection between a tree and an alignment

NWKIT 0.29.0 and later use a built-in FASTA reader; Biopython is not required. `--seqformat` currently accepts only `fasta`. Retained FASTA records keep their input order, headers, wrapping, and sequence text. Empty headers, duplicated sequence identifiers, content before the first header, and zero overlap are rejected.

### Command
```
nwkit intersection --infile input.nwk --outfile output.nwk --seqin input.fasta --seqout output.fasta
```

### input.nwk
```
(((A:1,B:1):1,(C:1,D:1):1):1,(E:1,F:1):1):0;
```
![Input tree before alignment intersection](https://user-images.githubusercontent.com/19270515/224093475-bade6d45-770b-4ea5-9ab6-765643b380f9.png)

### input.fasta
```
>A
ATGCAATAA
>C
ATGCATTAA
>D
ATGGATTAA
>F
ATGAGGTAA
```

### output.nwk
```
(((C:1,D:1):1,A:2):1,F:2):0;
```
![Tree restricted to tips present in the FASTA alignment](https://user-images.githubusercontent.com/19270515/224094268-2c93586a-f63c-492d-81af-6845d9ade2d3.png)

### output.fasta
```
>A
ATGCAATAA
>C
ATGCATTAA
>D
ATGGATTAA
>F
ATGAGGTAA
```

If both tree and sequence output would otherwise go to standard output, set either `--outfile` or `--seqout` to a file path.

Both `--infile2` and `--seqin` may use `-` for standard input, but only one input option in a command may do so. See [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions).

## Label matching

`--match complete` is the default and requires identical identifiers. `--match prefix` accepts a prefix relation in either direction, and `--match backward` does the same from the end of each identifier. Partial matching can be useful for suffix-bearing labels, but it is less strict than complete matching and should be checked for unintended correspondences.

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for leaf-set restriction and pruning. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
