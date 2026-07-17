## Overview

`nwkit annotate` joins a TSV table to uniquely named tree tips through an exact `leaf_name` key. It can attach table columns to tips, rename output properties, and aggregate descendant-tip values onto internal nodes. The result is an annotated Newick/NHX tree plus an optional per-value report.

## Input table

The table must contain one unique `leaf_name` row per represented tip:

```tsv
leaf_name	habitat	mass
A	forest	2.1
B	forest	2.5
C	wetland	3.0
D	wetland	NA
```

Duplicated `leaf_name` rows are rejected. By default, all columns except `leaf_name` are attached under their original names. Use `--columns` to select columns or repeat `--property-map COLUMN=PROPERTY` to rename them.

## Attach and aggregate values

```
nwkit annotate \
  --infile tree.nwk \
  --table traits.tsv \
  --property-map habitat=tip_habitat \
  --property-map mass=body_mass \
  --aggregate habitat:unique:clade_habitat \
  --aggregate mass:mean:mean_mass \
  --report annotation.tsv \
  --outfile annotated.nwk
```

`--aggregate COLUMN:METHOD[:PROPERTY]` may be repeated. If the output property is omitted, it defaults to `COLUMN_METHOD`.

Available methods are:

- `unique`: assign only when all nonmissing descendant values are the same
- `mode`: assign the most frequent value, breaking ties deterministically by text
- `count`: count nonmissing descendant values
- `mean`, `sum`, `min`, `max`: numeric aggregation
- `list`: a sorted, deduplicated `|`-separated list

Missing values are ignored during aggregation. `--missing-values CSV` controls which textual values are treated as missing; the default covers empty values, `NA`, `NaN`, `nan`, `?`, `missing`, and `unknown`.

## Unmatched rows and tips

`--unmatched warn` is the default and reports table-only rows and tree-only tips to standard error. `--unmatched error` stops when either side lacks a counterpart, while `--unmatched ignore` continues silently. These policies concern absent rows; present rows with configured missing values are recorded as missing instead.

## Annotation report

`--report PATH` writes a TSV with node identifier and class, descendant taxa, input column, output property, aggregation method, value, status, and reason. Statuses distinguish attached, aggregated, missing, not aggregated, and unmatched values. Retaining the report makes table joins and clade-level summaries inspectable without parsing the output Newick.
