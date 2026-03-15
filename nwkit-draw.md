## Overview

`nwkit draw` renders a phylogenetic tree to `pdf`, `png`, or `svg`.

By default, when leaf labels follow `GENUS_SPECIES` or `GENUS_SPECIES_SUFFIX`, internal nodes can be annotated as speciation nodes or duplication nodes. Speciation nodes are shown in blue and duplication nodes in red.

Support values attached to internal branches are drawn on the corresponding horizontal branches.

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
  --species_overlap_node_plot auto
```

In the default `auto` mode, node markers are shown only when all tip labels can be parsed as species labels.

## Custom species parsing

If your labels do not follow `GENUS_SPECIES[_...]`, provide `--species_regex`.

### Command
```
nwkit draw -i tree.nwk -o tree.svg \
  --species_regex '^([A-Za-z]+)\.([A-Za-z]+)\|'
```

When the regex contains capture groups, non-empty captured groups are joined with underscores.

## Disabling node markers

### Command
```
nwkit draw -i tree.nwk -o tree.svg \
  --species_overlap_node_plot no
```

## Other options

- `--image_format auto|pdf|png|svg`: infer the output format from `--outfile` or set it explicitly
- `--ladderize yes|no`: ladderize the tree before drawing
- `--species_overlap_node_plot yes|no|auto`: control speciation/duplication node markers
