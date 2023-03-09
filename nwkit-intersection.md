## Overview
`nwkit intersection` drops non-overlapping leaves/sequences between two trees or between a tree and an alignment.

## 1. Taking the intersection between two trees

### Command
```
nwkit intersection --infile input1.nwk --infile2 input2.nwk --outfile output.nwk
```

### input1.nwk
```
(((A:1,B:1):1,(C:1,D:1):1):1,(E:1,F:1):1):0;
```
![image](https://user-images.githubusercontent.com/19270515/224093475-bade6d45-770b-4ea5-9ab6-765643b380f9.png)

### input2.nwk
```
(((A:1,B:1):1,C:1):1,G:1):0;
```
![image](https://user-images.githubusercontent.com/19270515/224093650-7caf3077-815f-483f-9c62-5d21697c6ed1.png)

### output.nwk
```
(((A:1,B:1):1,C:2):1):0;
```
![image](https://user-images.githubusercontent.com/19270515/224093949-e041a1f9-6221-451a-a40c-071b193fff87.png)

## 2. Taking the intersection between a tree and an alignment

### Command
```
nwkit intersection --infile input.nwk --outfile output.nwk --seqin input.fasta --seqout output.fasta
```

### input.nwk
```
(((A:1,B:1):1,(C:1,D:1):1):1,(E:1,F:1):1):0;
```
![image](https://user-images.githubusercontent.com/19270515/224093475-bade6d45-770b-4ea5-9ab6-765643b380f9.png)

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
![image](https://user-images.githubusercontent.com/19270515/224094268-2c93586a-f63c-492d-81af-6845d9ade2d3.png)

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




