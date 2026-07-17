## Overview

`nwkit sample` selects a representative subset of leaves from a tree. It can run from a tree alone, or it can use a metadata table to filter and rank candidate leaves before sampling.

The default method is `max-pd`, a greedy phylogenetic-diversity selector. At each step, it chooses the leaf that adds the largest amount of previously uncovered branch length. If multiple leaves have the same gain, `--rank` order is used as a deterministic tie-breaker.

![Metadata filters retain tips A, C, and E; greedy maximum-phylogenetic-diversity sampling then selects A and C by their newly covered branch lengths.](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/sample-greedy-max-pd.svg)

*Figure 1. Metadata filtering followed by greedy maximum-PD sampling. In the worked example below, the filters exclude B for BUSCO completeness and D for sequence count, leaving A, C, and E. A and C each have an initial PD gain of 2, so the declared rank order breaks the tie in favor of A. Once A is selected, C adds 2 uncovered branch-length units whereas E adds 1; the final subset is therefore A and C with total PD 4.*

## Input metadata table

The metadata table is optional. When provided with `--trait`, it must contain a `leaf_name` column matching the input tree leaves. Other columns can be used by `--filter` and `--rank`.

### trait.tsv

| leaf_name | busco_complete_pct | num_seq | source |
| --- | ---: | ---: | --- |
| A | 92.1 | 50000 | genome |
| B | 78.5 | 12000 | transcriptome |
| C | 95.0 | 180000 | genome |
| D | 91.2 | 450000 | transcriptome |
| E | 88.0 | 90000 | genome |

## Filter and rank syntax

Use `--filter COLUMN:OP:VALUE` to keep leaves whose metadata value passes a condition. The option can be specified multiple times.

Supported operators:

| Operator | Meaning |
| --- | --- |
| `ge` | greater than or equal to |
| `gt` | greater than |
| `le` | less than or equal to |
| `lt` | less than |
| `eq` | equal to |
| `ne` | not equal to |

Use `--rank COLUMN:asc` or `--rank COLUMN:desc` to rank retained leaves. The option can be specified multiple times. For `--method max-pd`, rank order breaks ties. For `--method ranked`, the first `--n` ranked leaves are selected.

## 1. Sample leaves from a tree only

### Command

```bash
nwkit sample \
  --infile input.nwk \
  --outfile sampled.nwk \
  --n 2
```

### input.nwk

```text
(((A:1,B:1):1,C:1):1,(D:1,E:1):1);
```

### sampled.nwk

```text
(A:3,D:2);
```

## 2. Filter by metadata and select a diverse subset

### Command

```bash
nwkit sample \
  --infile input.nwk \
  --trait trait.tsv \
  --outfile sampled.nwk \
  --output-table sampled.tsv \
  --n 2 \
  --method max-pd \
  --filter busco_complete_pct:ge:80 \
  --filter num_seq:le:200000 \
  --rank num_seq:asc \
  --rank busco_complete_pct:desc
```

This command keeps leaves with BUSCO completeness of at least 80 and at most 200,000 sequences. It then selects two leaves with greedy phylogenetic-diversity maximization. If multiple leaves add the same PD gain, leaves with fewer sequences and then higher BUSCO completeness are preferred.

### input.nwk

```text
((A:1,B:1):1,(C:1,D:1):1,E:1);
```

### sampled.tsv

| sample_order | leaf_name | pd_gain | pd_total | busco_complete_pct | num_seq | source |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | A | 2.0 | 2.0 | 92.1 | 50000 | genome |
| 2 | C | 2.0 | 4.0 | 95.0 | 180000 | genome |

### sampled.nwk

```text
(A:2,C:2);
```

## 3. Select the best ranked candidates

Use `--method ranked` when the tree should only be pruned after metadata filtering and ranking, without maximizing phylogenetic diversity.

### Command

```bash
nwkit sample \
  --infile input.nwk \
  --trait trait.tsv \
  --outfile sampled.nwk \
  --output-table sampled.tsv \
  --n 2 \
  --method ranked \
  --filter busco_complete_pct:ge:80 \
  --filter num_seq:le:200000 \
  --rank num_seq:asc
```

With the example table above, this selects the two retained leaves with the lowest `num_seq` values.

## Options

- `--n INT`: Number of leaves to select.
- `--method max-pd|ranked`: Sampling method. Default is `max-pd`.
- `--trait PATH`: Optional metadata TSV with a `leaf_name` column.
- `--filter COLUMN:OP:VALUE`: Candidate filter. Can be specified multiple times.
- `--rank COLUMN:asc|desc`: Candidate rank order. Can be specified multiple times.
- `--allow-fewer yes|no`: Allow fewer than `--n` leaves if filtering leaves too few candidates.
- `--output-table PATH`: Optional TSV report of selected leaves.
