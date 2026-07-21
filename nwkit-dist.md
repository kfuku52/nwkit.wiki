## Overview

`nwkit dist` calculates the rooted Robinson–Foulds (RF) distance between two trees. Both inputs must be rooted and must contain the same unique, non-empty leaf labels. Branch lengths and node names do not affect the RF distance.

Use [`nwkit diff`](https://github.com/kfuku52/nwkit/wiki/nwkit-diff) instead when you need to inspect which clades, values, properties, taxon sets, or root splits differ.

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

```tsv
rf_dist	max_rf_dist
4	4
```

- `rf_dist` is the rooted Robinson–Foulds distance ([Robinson and Foulds 1981](https://doi.org/10.1016/0025-5564(81)90043-2)).
- `max_rf_dist` is the maximum RF distance for the two trees after applying the comparison rules.

The result is written to standard output when `--outfile -` is used or omitted.
