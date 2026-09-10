## Overview

`nwkit diff` compares two trees and writes a machine-readable TSV rather than reducing the result to one distance. It reports leaf-set overlap, the projected root split, clade or edge correspondence, node names, support, branch lengths, and selected NHX properties.

## Examples

### Command

```
nwkit diff \
  --infile target.nwk \
  --infile2 source.nwk \
  --comparison rooted \
  --target intnode \
  --outfile differences.tsv
```

### Input

#### target.nwk

```
((A:1,B:1)AB:2,C:3);
```

#### source.nwk

```
((A:1,B:1)XY:4,C:3);
```

### Output

#### differences.tsv

The excerpt below shows the columns most relevant to this comparison.

| record_type | comparison | status | reason | target_name | source_name | target_length | source_length | length_delta |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| summary | leaf_set | same | shared=3,target_only=0,source_only=0 |  |  |  |  |  |
| summary | root_split | same | projected_root_bipartition |  |  |  |  |  |
| node | rooted_clade | exact_match | matching_descendant_taxa | AB | XY | 2.0 | 4.0 | -2.0 |

The two trees contain the same rooted clade, but that clade has different names and branch lengths. The complete output also retains node identifiers, taxon sets, support values, and requested NHX properties.

`--comparison rooted` compares rooted descendant clades. `--comparison unrooted` compares canonical edge splits and is appropriate when root placement itself should not determine edge correspondence.

`--target all|root|leaf|intnode` controls which node class appears in detailed rows. Summary rows for the leaf set and root split are always included.

## Different taxon sets

The default `--taxon-mode exact` requires identical unique tip labels. With `--taxon-mode intersection`, correspondence is evaluated on shared tips and unique results are labelled `projected_match`. A projected row is deliberately marked `transferable=false`: it documents shared-tip equivalence without asserting original-edge identity.

```
nwkit diff \
  --infile target.nwk \
  --infile2 source.nwk \
  --taxon-mode intersection \
  --comparison unrooted \
  --outfile shared-tip-diff.tsv
```

Ambiguous projections are reported rather than resolved by position. See [Tree matching and projected matches](https://github.com/kfuku52/nwkit/wiki/Tree-matching-and-projected-matches).

## Comparing NHX properties

Repeat `--property` to include arbitrary properties as JSON objects in `target_properties` and `source_properties`:

```
nwkit diff \
  --infile annotated_a.nwk \
  --infile2 annotated_b.nwk \
  --property state \
  --property posterior \
  --outfile annotation-diff.tsv
```

## Report fields

The TSV contains two record types:

- `summary` rows describe the leaf set and root split;
- `node` rows describe exact, projected, target-only, source-only, ambiguous, or unmatched clades or splits.

Detailed rows retain node identifiers, source and target taxon sets, the shared clade or split, names, support and its delta, lengths and their delta, requested properties, status, and reason. Numeric deltas are `target - source`.

## Use as a workflow gate

`--fail-on-difference yes` writes the TSV and then exits nonzero if it contains a different, unresolved, target-only, source-only, ambiguous, or unmatched result. This is useful before composition or in continuous integration:

```
nwkit diff \
  --infile expected.nwk \
  --infile2 observed.nwk \
  --fail-on-difference yes \
  --outfile verification.tsv
```

## References

- Robinson, D.F.; Foulds, L.R. (1981). [Comparison of phylogenetic trees](https://doi.org/10.1016/0025-5564(81)90043-2). *Mathematical Biosciences* 53:131–147. Conceptual background: comparing clades and splits; the detailed NWKIT report is a separate interface.
