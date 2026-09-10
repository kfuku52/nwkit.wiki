## Overview

`nwkit annotate` joins a TSV table to uniquely named tree tips through an exact `leaf_name` key. It can attach table columns to tips, rename output properties, and aggregate descendant-tip values onto internal nodes. The result is an annotated Newick/NHX tree plus an optional per-value report.

![A trait table is joined to phylogenetic tips by leaf name, and habitat and mass values are aggregated onto internal nodes.](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/annotate-phylogenetic-tree.svg)

*Figure 1. Table-to-tree annotation and descendant aggregation. Trait-table rows are joined to terminal nodes by exact `leaf_name`; selected columns become tip properties, and explicit aggregation rules derive clade-level properties from nonmissing descendant values. In this example, `unique` assigns habitat only within uniform clades, whereas `mean` summarizes body mass.*

## Examples

### Command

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

### Input

#### tree.nwk

```
((A:1,B:1):1,(C:1,D:1):1);
```

#### traits.tsv

```tsv
leaf_name	habitat	mass
A	forest	2.1
B	forest	2.5
C	wetland	3.0
D	wetland	NA
```

### Output

#### annotated.nwk

```
((A:1[&&NHX:body_mass=2.1:tip_habitat=forest],B:1[&&NHX:body_mass=2.5:tip_habitat=forest]):1[&&NHX:clade_habitat=forest:mean_mass=2.3],(C:1[&&NHX:body_mass=3.0:tip_habitat=wetland],D:1[&&NHX:tip_habitat=wetland]):1[&&NHX:clade_habitat=wetland:mean_mass=3.0])[&&NHX:mean_mass=2.533333333333333];
```

The tip properties come directly from `traits.tsv`. Internal-node properties summarize the nonmissing descendant values.

## Input table

The table must contain one unique `leaf_name` row per represented tip. Duplicated `leaf_name` rows are rejected. By default, all columns except `leaf_name` are attached under their original names. Use `--columns` to select columns or repeat `--property-map COLUMN=PROPERTY` to rename them.

## Aggregation methods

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

`--report PATH` writes a TSV with `branch_id`, `node_class`, `descendant_taxa`, input column, output property, aggregation method, value, status, and reason. Statuses distinguish attached, aggregated, missing, not aggregated, and unmatched values. Retaining the report makes table joins and clade-level summaries inspectable without parsing the output Newick.

`leaf_name` and missing-value handling follow the shared [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions).

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for tip properties and descendant aggregation. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
- Zmasek, C.M.; Eddy, S.R. (2001). [ATV: display and manipulation of annotated phylogenetic trees](https://doi.org/10.1093/bioinformatics/17.4.383). *Bioinformatics* 17:383–384. Format background for the annotated-tree properties used by this command.
