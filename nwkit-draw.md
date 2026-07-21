## Overview

`nwkit draw` renders a phylogenetic tree to `pdf`, `png`, or `svg`.

By default, when leaf labels follow `GENUS_SPECIES` or `GENUS_SPECIES_SUFFIX`, internal nodes can be annotated as speciation nodes or duplication nodes. Speciation nodes are shown in blue and duplication nodes in red.

Support values attached to internal branches are drawn on the corresponding horizontal branches.
Tip labels can also be colored from a trait table.

## Basic example

### Command
```
nwkit draw -i tree.nwk -o tree.svg
```

### Output
![Example output](nwkit_draw_00.png)

## Species-aware node annotation

### Command
```
nwkit draw -i tree.nwk -o tree.svg \
  --species-overlap-node-plot auto
```

In the default `auto` mode, node markers are shown only when all tip labels can be parsed as species labels.

## Custom species parsing

If your labels do not follow `GENUS_SPECIES[_...]`, provide `--species-regex`, choose another `--species-parser` preset, or provide `--species-map-tsv`.

### Command
```
nwkit draw -i tree.nwk -o tree.svg \
  --species-regex '^([A-Za-z]+)\.([A-Za-z]+)\|'
```

When the regex contains capture groups, non-empty captured groups are joined with underscores.

## Disabling node markers

### Command
```
nwkit draw -i tree.nwk -o tree.svg \
  --species-overlap-node-plot no
```

## Coloring tip labels with a trait table

When `--trait` and `--group-by` are supplied, leaf labels are colored by group and the groups are added to the legend.

### Command
```
nwkit draw -i tree.nwk -o tree.svg \
  --trait traits.tsv \
  --group-by habitat
```

The trait table must contain a `leaf_name` column and the selected grouping column.

### Example input (`tree.nwk`)
```text
((A:1,B:1):1,(C:1,D:1):1);
```

### Example input (`traits.tsv`)

| leaf_name | habitat |
| --- | --- |
| A | forest |
| B | forest |
| C | marine |

### Example output (`tree.svg` / `tree.png`)
![Trait-colored example output](nwkit_draw_trait_01.png)

## Filtering support labels

### Command
```
nwkit draw -i tree.nwk -o tree.svg \
  --species-overlap-node-plot no \
  --support-min 90
```

## Other options

- `--image-format auto|pdf|png|svg`: infer the output format from `--outfile` or set it explicitly
- `--ladderize yes|no`: ladderize the tree before drawing
- `--species-overlap-node-plot yes|no|auto`: control speciation/duplication node markers
- `--trait PATH`: optional TSV used for tip-label coloring
- `--group-by COLUMN`: trait column used for coloring tip labels
- `--trait-palette NAME`: Matplotlib colormap used for trait-group colors
- `--support-labels yes|no`: enable or disable support labels
- `--support-min FLOAT`: show only support labels at or above the threshold

The trait table uses the shared `leaf_name`, missing-value, and unmatched-row rules described in [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions).
