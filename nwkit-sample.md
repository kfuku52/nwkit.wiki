## Overview

`nwkit sample` selects a smaller, reproducible set of leaves from a phylogenetic tree. It can work from the tree alone, or it can use a metadata table to remove unsuitable leaves and define deterministic priorities before sampling.

The command follows three stages:

1. **Filter** the candidate pool with zero or more metadata conditions.
2. **Select** `--n` leaves with either `max-pd` or `ranked`.
3. **Write** the pruned tree and, optionally, a TSV selection report containing selection order, phylogenetic diversity (PD) gain, cumulative PD, and input metadata.

![Worked maximum-PD example: the input tree and trait table contain ten leaves; metadata filters retain seven candidates; greedy maximum phylogenetic diversity selects G, I, A, E, and C. Selected paths are blue, while filtered or unselected paths are gray.](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/sample-greedy-max-pd.svg)

*Figure 1. The same topology is followed from 10 input leaves to 7 filtered candidates and 5 selected representatives. Blue paths are retained or selected; gray paths are filtered or not selected. Numbered circles show greedy order, and PD gain is the newly covered branch length. For completeness, gray ranks 6 and 7 show how the greedy order would continue beyond the `--n 5` cutoff: `J` would add 2 units and `H` would add 1. They are not written to the actual five-leaf output table.*

### Choose a selection method

| Goal | Method | What determines the next leaf? | Role of `--rank` |
| --- | --- | --- | --- |
| Preserve as much branch-length diversity as possible | `max-pd` (default) | Largest amount of branch length not yet covered by selected leaves | Deterministic tie-breaker only |
| Keep the highest-priority records | `ranked` | Position after filtering and ranking | Primary selection rule |

Both methods prune the output tree to the selected leaves while preserving path lengths. Singleton nodes created by pruning are collapsed; when `--n 1` selects one leaf, the output is a direct one-tip Newick such as `A:3;`, not `(A:3);`. The optional `--report` records `pd_gain` and `pd_total`; with `ranked`, these values describe the selected set but do not influence it.

## Quick start: sample from a tree

Without `--trait`, every leaf in the input tree is a candidate. The default `max-pd` method first selects the leaf with the largest root-to-tip contribution, then repeatedly selects the leaf with the largest uncovered branch-length contribution.

### input.nwk

```text
(((A:1,B:1):1,C:1):1,(D:1,E:1):1);
```

### Command

```bash
nwkit sample \
  --infile input.nwk \
  --outfile sampled.nwk \
  --n 2
```

### sampled.nwk

```text
(A:3,D:2);
```

`A` contributes 3 branch-length units in the first iteration. After its path is covered, `D` contributes the largest remaining gain, 2 units.

## Worked example: filter 10 leaves and select 5 with maximum PD

This example starts with 10 leaves, applies two quality filters, and selects 5 phylogenetically diverse representatives. Every number below was generated with the shown inputs and command.

### input.nwk

```text
((((A:1,B:1):1,(C:1,D:1):1):1,((E:1,F:1):1,(G:1,H:1):1):1):1,(I:2,J:2):2);
```

### trait.tsv

The metadata file is tab-delimited. It must contain a column named exactly `leaf_name`, whose values match leaf names in the input tree. Other columns may be referenced by `--filter` and `--rank`.

```text
leaf_name	busco_complete_pct	num_seq
A	96.8	50000
B	78.4	12000
C	92.3	180000
D	88.7	450000
E	94.6	90000
F	76.9	150000
G	98.2	160000
H	85.1	110000
I	91.5	70000
J	89.8	120000
```

Use literal tab characters between fields in the file. Numeric values should not contain thousands separators.

### Command

```bash
nwkit sample \
  --infile input.nwk \
  --trait trait.tsv \
  --outfile sampled.nwk \
  --report sampled.tsv \
  --n 5 \
  --method max-pd \
  --filter busco_complete_pct:ge:80 \
  --filter num_seq:le:200000 \
  --rank busco_complete_pct:desc
```

The command proceeds as follows:

1. Repeated `--filter` options are combined with **AND**. `B` and `F` fail `BUSCO >= 80`; `D` fails `num_seq <= 200000`. The retained candidates are `A`, `C`, `E`, `G`, `H`, `I`, and `J`.
2. The retained candidates are ranked by decreasing BUSCO completeness: `G`, `A`, `E`, `C`, `I`, `J`, `H`. With `max-pd`, this order resolves ties only; it cannot override a larger PD gain.
3. Greedy maximum-PD selection chooses `G`, `I`, `A`, `E`, and `C`, with marginal gains of 4, 4, 3, 2, and 2 branch-length units. The resulting total PD is 15.

The tie-breaker is used at every round in this deliberately symmetric tree:

| Round | Selected leaf | PD gain | Equal-gain candidates resolved by BUSCO rank |
| ---: | --- | ---: | --- |
| 1 | `G` | 4 | All seven retained candidates have an initial gain of 4 |
| 2 | `I` | 4 | `I`, `J` |
| 3 | `A` | 3 | `A`, `C` |
| 4 | `E` | 2 | `E`, `C`, `J` |
| 5 | `C` | 2 | `C`, `J` |

Figure 1 visualizes these inputs, the three excluded leaves, the five selected leaves, and the gray continuation of the greedy order beyond the cutoff.

### sampled.tsv

```text
sample_order	leaf_name	pd_gain	pd_total	busco_complete_pct	num_seq
1	G	4.0	4.0	98.2	160000
2	I	4.0	8.0	91.5	70000
3	A	3.0	11.0	96.8	50000
4	E	2.0	13.0	94.6	90000
5	C	2.0	15.0	92.3	180000
```

- `sample_order` is the actual selection order, independent of the leaf order in the output Newick tree.
- `pd_gain` is the branch length first covered when that leaf is selected.
- `pd_total` is cumulative covered branch length after that selection.
- Metadata columns from `trait.tsv` are copied into the output table for traceability.

### sampled.nwk

```text
(((A:2,C:2):1,(E:2,G:2):1):1,I:4);
```

## Ranked selection instead of maximum PD

Use `--method ranked` when metadata priority should determine the subset and the tree should be pruned only after selection. For example, the following command selects the five retained records with the fewest sequences:

```bash
nwkit sample \
  --infile input.nwk \
  --trait trait.tsv \
  --outfile ranked.nwk \
  --report ranked.tsv \
  --n 5 \
  --method ranked \
  --filter busco_complete_pct:ge:80 \
  --filter num_seq:le:200000 \
  --rank num_seq:asc
```

After filtering, ascending `num_seq` order is `A`, `I`, `E`, `H`, `J`, `G`, `C`. The first five leaves are therefore `A`, `I`, `E`, `H`, and `J`.

### ranked.tsv

```text
sample_order	leaf_name	pd_gain	pd_total	busco_complete_pct	num_seq
1	A	4.0	4.0	96.8	50000
2	I	4.0	8.0	91.5	70000
3	E	3.0	11.0	94.6	90000
4	H	2.0	13.0	85.1	110000
5	J	2.0	15.0	89.8	120000
```

### ranked.nwk

```text
(((E:2,H:2):1,A:3):1,(I:2,J:2):2);
```

The Newick leaf order follows the pruned topology. Use `sample_order` when selection order matters.

## Filter and rank syntax

### Filters

Use `--filter COLUMN:OP:VALUE`. Repeat the option to combine conditions with **AND**. Missing values do not pass a filter.

| Operator | Meaning | Example |
| --- | --- | --- |
| `ge` | Greater than or equal to | `--filter busco_complete_pct:ge:80` |
| `gt` | Greater than | `--filter coverage:gt:10` |
| `le` | Less than or equal to | `--filter num_seq:le:200000` |
| `lt` | Less than | `--filter contamination_pct:lt:5` |
| `eq` | Exact text match | `--filter source:eq:genome` |
| `ne` | Exact text mismatch | `--filter status:ne:excluded` |

The `ge`, `gt`, `le`, and `lt` operators require numeric column values. The `eq` and `ne` operators compare text exactly.

### Ranks

Use `--rank COLUMN:asc` or `--rank COLUMN:desc`. Multiple rank rules are applied from left to right, with `leaf_name` ascending as the final deterministic fallback. Without `--rank`, ties fall back directly to `leaf_name` ascending.

```bash
--rank num_seq:asc --rank busco_complete_pct:desc
```

This means “prefer fewer sequences; if sequence counts are equal, prefer higher BUSCO completeness.” For `max-pd`, this ranked order is consulted only when two or more candidates have equal marginal PD gain. For `ranked`, it directly determines which leaves are selected.

## Input requirements and options

- `-i, --infile PATH`: Input Newick tree. Leaves must be named uniquely.
- `-o, --outfile PATH`: Output Newick tree pruned to the selected leaves.
- `--n INT`: Number of leaves to select. Default: `1`.
- `--method max-pd|ranked`: Selection method. Default: `max-pd`.
- `--trait PATH`: Optional metadata TSV. When supplied, it must contain a non-empty, unique `leaf_name` column. Table-only rows and tree-only leaves follow `--unmatched`; tree-only leaves are retained with missing metadata and therefore fail filters on missing values.
- `--filter COLUMN:OP:VALUE`: Candidate filter. Repeat to combine conditions with AND.
- `--rank COLUMN:asc|desc`: Candidate priority. Repeat to define successive tie-break keys.
- `--allow-fewer yes|no`: Allow fewer than `--n` leaves if too few pass the filters. Default: `no`.
- `--report PATH`: Optional TSV report containing selection order, PD values, and copied metadata.

Run `nwkit sample --help` for common tree-format, quoted-name, and provenance-audit options.

The metadata table follows the shared `leaf_name`, missing-value, and unmatched-row rules described in [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions). The former `--output-table` name remains a deprecated compatibility alias for `--report`.

## References

- Faith, D.P. (1992). [Conservation evaluation and phylogenetic diversity](https://doi.org/10.1016/0006-3207(92)91201-3). *Biological Conservation* 61:1–10. Methodological foundation: phylogenetic diversity as retained evolutionary branch length. NWKIT’s greedy selection order and metadata filters are described above.
