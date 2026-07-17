## Overview

`nwkit sample` reduces a tree to a smaller, reproducible set of leaves. You can sample directly from the tree, or use a metadata table to remove unsuitable leaves and control how ties or ranks are handled.

The command always follows the same three-stage pipeline:

1. **Filter** the candidate leaves with zero or more metadata rules.
2. **Select** `--n` leaves with either `max-pd` or `ranked`.
3. **Write** the pruned tree and, optionally, an audit table containing the selection order and phylogenetic-diversity (PD) gains.

![Workflow for nwkit sample: combine a tree with optional metadata, filter the candidate pool, select leaves with max-pd or ranked, and write a pruned tree plus an optional audit table.](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/sample-workflow.svg)

*Figure 1. The same filtering stage feeds two different selection strategies. `max-pd` uses rank only to resolve equal PD gains; `ranked` uses rank as the selection criterion.*

### Choose a selection method

| Goal | Method | What determines the next leaf? | Role of `--rank` |
| --- | --- | --- | --- |
| Preserve as much branch-length diversity as possible | `max-pd` (default) | Largest amount of branch length not yet covered by selected leaves | Deterministic tie-breaker only |
| Keep the highest-priority records | `ranked` | Position after filtering and ranking | Primary selection rule |

For both methods, the output tree is pruned to the selected leaves while preserving path lengths. The optional `--output-table` reports `pd_gain` and cumulative `pd_total`; with `ranked`, these values describe the result but do not influence which leaves are selected.

## Quick start: sample from a tree

With no metadata table, all leaves are candidates. The default `max-pd` method selects the leaf with the largest root-to-tip branch-length contribution, then repeatedly adds the leaf with the largest uncovered contribution.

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

Here, `A` contributes 3 branch-length units in the first iteration. After its path is covered, `D` contributes the largest remaining gain, 2 units.

## Worked example: filter, rank, and maximize PD

Suppose the tree contains five candidate leaves, but you want two representatives that meet both a completeness threshold and a sequence-count limit.

### input.nwk

```text
((A:1,B:1):1,(C:1,D:1):1,E:1);
```

### trait.tsv

The `leaf_name` column is required and must match names in the input tree. Any other columns may be referenced by `--filter` or `--rank`.

| leaf_name | busco_complete_pct | num_seq | source |
| --- | ---: | ---: | --- |
| A | 92.1 | 50,000 | genome |
| B | 78.5 | 12,000 | transcriptome |
| C | 95.0 | 180,000 | genome |
| D | 91.2 | 450,000 | transcriptome |
| E | 88.0 | 90,000 | genome |

> The TSV file itself should contain plain numeric values such as `50000`, without thousands separators.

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

The command proceeds as follows:

1. The two filters are combined with **AND**. `B` fails the BUSCO threshold and `D` exceeds the sequence-count limit, leaving `A`, `C`, and `E`.
2. The retained candidates are ranked by lower `num_seq`, then by higher `busco_complete_pct`: `A`, `E`, `C`.
3. In the first `max-pd` iteration, `A` and `C` each have a gain of 2. `A` wins because it appears earlier in the declared rank order.
4. After `A` is selected, `C` still adds 2 uncovered units while `E` adds 1, so `C` is selected next.

![Worked maximum-PD example: filters retain A, C, and E; A wins an initial tie with C by rank, then C has the largest remaining gain.](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/sample-greedy-max-pd.svg)

*Figure 2. Greedy maximum-PD selection is based on marginal gain at each iteration. Rank decides between equal gains; it does not override a larger gain.*

### sampled.tsv

| sample_order | leaf_name | pd_gain | pd_total | busco_complete_pct | num_seq | source |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | A | 2.0 | 2.0 | 92.1 | 50,000 | genome |
| 2 | C | 2.0 | 4.0 | 95.0 | 180,000 | genome |

- `pd_gain` is the branch length newly covered when that leaf is selected.
- `pd_total` is the cumulative branch length covered through that selection step.
- Metadata columns are copied from `trait.tsv` for traceability.

### sampled.nwk

```text
(A:2,C:2);
```

## Ranked selection instead of maximum PD

Use `--method ranked` when metadata priority should determine the subset and the tree should be pruned only after selection.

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

After filtering, the ascending `num_seq` order is `A`, `E`, `C`. The command therefore selects `A` and `E`, even though `C` would add more phylogenetic diversity than `E`.

### sampled.tsv

| sample_order | leaf_name | pd_gain | pd_total | busco_complete_pct | num_seq | source |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | A | 2.0 | 2.0 | 92.1 | 50,000 | genome |
| 2 | E | 1.0 | 3.0 | 88.0 | 90,000 | genome |

### sampled.nwk

```text
(E:1,A:2);
```

The leaf order in Newick follows the pruned tree topology; use `sample_order` in `sampled.tsv` when the selection order matters.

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

Use `--rank COLUMN:asc` or `--rank COLUMN:desc`. Multiple rank rules are applied from left to right, and `leaf_name` ascending is the final deterministic fallback. If no `--rank` option is supplied, ties are resolved by `leaf_name` ascending.

```bash
--rank num_seq:asc --rank busco_complete_pct:desc
```

This means “prefer fewer sequences; if sequence counts are equal, prefer higher BUSCO completeness.”

## Options

- `--n INT`: Number of leaves to select. Must be positive.
- `--method max-pd|ranked`: Selection method. Default: `max-pd`.
- `--trait PATH`: Optional metadata TSV containing a `leaf_name` column.
- `--filter COLUMN:OP:VALUE`: Candidate filter. May be specified multiple times.
- `--rank COLUMN:asc|desc`: Candidate rank order. May be specified multiple times.
- `--allow-fewer yes|no`: Allow fewer than `--n` leaves when too few candidates pass the filters. Default: `no`.
- `--output-table PATH`: Optional TSV report containing selection order, PD gains, and metadata.
