## Overview

`nwkit dist` compares two trees with topology-, branch-length-, and
leaf-to-leaf-path metrics. Both inputs must contain exactly the same unique,
non-empty leaf labels. By default, `--metric all` reports all six metrics in a
long-form TSV with one metric per row.

Use [`nwkit diff`](https://github.com/kfuku52/nwkit/wiki/nwkit-diff) instead
when you need to inspect which clades, values, properties, taxon sets, or root
splits differ.

## Example

### Command

```bash
nwkit dist \
  --infile tree1.nwk \
  --infile2 tree2.nwk \
  --outfile distance.tsv
```

### tree1.nwk

```text
((A:1,B:1):1,(C:1,D:1):1);
```

### tree2.nwk

```text
((A:1,C:1):1,(B:1,D:1):1);
```

### distance.tsv

| metric | comparison | num_taxa | distance | max_distance |
| --- | --- | ---: | ---: | ---: |
| rf | rooted | 4 | 4 | 4 |
| normalized-rf | rooted | 4 | 1.0 | 1.0 |
| weighted-rf | rooted | 4 | 4.0 | |
| branch-score | rooted | 4 | 2.0 | |
| path-topological | root-independent | 4 | 2.0 | |
| path-length | root-independent | 4 | 4.0 | |

The result is written to standard output when `--outfile -` is used or
omitted.

## Metrics

`--metric` may be repeated or given a comma-separated list. Metric names are
case-insensitive; output always uses the canonical lowercase names below.

| Metric | Definition | Uses branch lengths |
| --- | --- | --- |
| `rf` | Number of clades or splits present in one tree but not the other ([Robinson and Foulds 1981](https://doi.org/10.1016/0025-5564(81)90043-2)) | No |
| `normalized-rf` | `rf / max_distance`; defined as `0` when `max_distance` is `0` | No |
| `weighted-rf` | L1 distance between matching clade/split branch-length vectors; a missing clade/split has length `0` | Yes |
| `branch-score` | Euclidean (L2) distance between the same branch-length vectors | Yes |
| `path-topological` | Euclidean distance between vectors of edge counts for every unordered leaf pair | No |
| `path-length` | Euclidean distance between vectors of branch-length path distances for every unordered leaf pair | Yes |

The weighted RF and branch-score definitions follow the edge-length comparison
described in the
[DendroPy tree-comparison documentation](https://jeetsukumaran.github.io/DendroPy/library/treecompare.html).

Examples:

```bash
# Default: all six metrics
nwkit dist --infile tree1.nwk --infile2 tree2.nwk

# Topology-only input without branch lengths
nwkit dist --infile tree1.nwk --infile2 tree2.nwk \
  --metric rf,path-topological

# The option may also be repeated
nwkit dist --infile tree1.nwk --infile2 tree2.nwk \
  --metric rf --metric normalized-rf
```

Repeated metric names are reported once. `all` expands to the six rows in the
order shown in the example.

## Rooted and unrooted comparisons

`--comparison rooted` is the default. It treats descendant clades as distinct
features, so trees must be structurally rooted when any of `rf`,
`normalized-rf`, `weighted-rf`, or `branch-score` is selected.

`--comparison unrooted` compares canonical root-independent edge splits. For a
binary displayed root, the lengths of its two child edges are added because
they are the two halves of one unrooted edge. ETE's RF implementation likewise
uses its unrooted-tree comparison mode; see the
[ETE Tree reference](https://etetoolkit.github.io/ete/reference/reference_tree.html).

`path-topological` and `path-length` use leaf-to-leaf paths and do not depend on
the displayed root. Their `comparison` output value is therefore always
`root-independent`. For `path-topological`, a binary displayed root is
suppressed so that its two child edges count as one unrooted edge.

## Branch-length requirements

Selecting `weighted-rf`, `branch-score`, or `path-length` requires a branch
length on every non-root edge in both trees. Every length must be finite and
nonnegative. The root node's own length, if present, is ignored.

Because `all` is the default, trees without complete branch lengths must select
only topology metrics explicitly, for example:

```bash
nwkit dist --infile tree1.nwk --infile2 tree2.nwk \
  --metric rf,normalized-rf,path-topological
```

## Output columns

| Column | Meaning |
| --- | --- |
| `metric` | Canonical metric name |
| `comparison` | `rooted`, `unrooted`, or `root-independent` |
| `num_taxa` | Number of shared leaves; the two input sets must match exactly |
| `distance` | Calculated distance |
| `max_distance` | RF maximum or `1.0` for normalized RF; empty when the metric has no fixed maximum |

## Compatibility

The former `-d` and `--dist` option names remain accepted but write a warning
to standard error directing users to `--metric`. The exact legacy invocation
`-d RF` or `--dist RF` also retains the historical two-column output:

```tsv
rf_dist	max_rf_dist
4	4
```

Use `--metric rf` for the canonical long-form output.

## References

- Robinson, D.F.; Foulds, L.R. (1981). [Comparison of phylogenetic trees](https://doi.org/10.1016/0025-5564(81)90043-2). *Mathematical Biosciences* 53:131–147. Method: Robinson–Foulds topological distance.
- Kuhner, M.K.; Felsenstein, J. (1994). [A simulation comparison of phylogeny algorithms under equal and unequal evolutionary rates](https://doi.org/10.1093/oxfordjournals.molbev.a040126). *Molecular Biology and Evolution* 11:459–468. Method: branch-score distance between branch-length vectors.
- Steel, M.A.; Penny, D. (1993). [Distributions of Tree Comparison Metrics--Some New Results](https://doi.org/10.1093/sysbio/42.2.126). *Systematic Biology* 42:126–141. Method background: tree comparison using pairwise path differences.
