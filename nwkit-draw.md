## Overview

`nwkit draw` renders a phylogenetic tree to `pdf`, `png`, or `svg`.

By default, when leaf labels follow `GENUS_SPECIES` or `GENUS_SPECIES_SUFFIX`, internal nodes can be annotated as speciation nodes or duplication nodes. Speciation nodes are shown in blue and duplication nodes in red.

Support values attached to internal branches are drawn on the corresponding horizontal branches.
Tip labels can also be colored from a trait table. Newick/NHX properties can be shown as tip badges, node labels, or probability pies, allowing the output of commands such as `nwkit annotate` and `nwkit asr` to be drawn directly.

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

Support values and internal node names are independent Newick fields and can
be shown together. Parsed Newick names are available as the `name` property:

```bash
nwkit draw -i named-and-supported.nhx -o annotated.svg \
  --species-overlap-node-plot no \
  --support-labels yes --support-min 0.9 \
  --node-label-property name \
  --node-label-target root,intnode
```

Use a threshold on the same scale as the input support values (`0.9` for
proportions or `90` for percentages). `--node-label-property` also accepts any
other Newick/NHX property. Numeric formatting and selection are controlled by
`--node-label-decimals`, `--node-label-prefix`, and repeatable
`--node-label-filter PROPERTY:OP:VALUE` options.

## Drawing properties attached by `nwkit annotate`

`--tip-badge-property` reads a property from the input Newick/NHX tree; it does not re-read the source trait table. This makes the drawing a direct representation of the annotated tree.

Using the example `tree.nwk` above, save this table as `states.tsv`:

| leaf_name | state |
| --- | --- |
| A | X |
| B | X |
| C | Y |
| D |  |

Then attach the observed states and pipe the annotated tree directly to `nwkit draw`:

```bash
nwkit annotate -i tree.nwk \
  --table states.tsv \
  --columns state \
| nwkit draw -i - -o annotated.svg \
  --species-overlap-node-plot no \
  --tip-badge-property state \
  --tip-badge-missing-label NA \
  --property-color 'state:X=#BFD7EA' \
  --property-color 'state:Y=#F7D59C' \
  --property-color 'state:NA=#EEEEEE'
```

The more specific `PROPERTY:VALUE=COLOR` form is useful when the same categorical value is displayed differently in separate layers. `VALUE=COLOR` remains available as a general mapping. When a tip lacks the selected property, `--tip-badge-missing-label` displays an explicit fallback such as `NA`; without this option the badge is omitted.

## Drawing ancestral-state probabilities

With `--tree-annotation all`, `nwkit asr` writes `asr_p_STATE` posterior properties to every node. These can be displayed as pie markers. A separate property can be printed as a node label, optionally after property-based filtering.

```bash
nwkit asr -i tree.nwk \
  --trait states.tsv \
  --state-column state \
  --states X,Y \
  --tree-out asr.nhx \
  --tree-annotation all \
  -o asr.tsv

nwkit draw -i asr.nhx -o asr.svg \
  --species-overlap-node-plot no \
  --node-pie-properties asr_p_X,asr_p_Y \
  --node-pie-target all \
  --property-color 'asr_p_X=#56B4E9' \
  --property-color 'asr_p_Y=#E69F00'
```

Here every node uses the same probability-pie encoding. An observed tip has a
single-color pie, while an imputed tip generally retains sectors for multiple
states. To keep pies on the root and internal nodes but restrict leaf pies, add
`--node-pie-leaf-filter PROPERTY:OP:VALUE`. This option and
`--node-label-filter` accept `ge`, `gt`, `le`, `lt`, `eq`, or `ne`; repeated
filters are combined with AND. `--node-label-prefix` can prepend text such as
`P(Y)=` when a numeric property is displayed.

## Root markers and panel-sized output

Explicit dimensions are useful when several trees will be assembled into one figure.

```bash
nwkit draw -i rooted.nwk -o rooted.svg \
  --species-overlap-node-plot no \
  --figure-width 1.25 \
  --figure-height 2.0 \
  --label-panel-width 0.35 \
  --font-size 8 \
  --tip-label-position branch-end \
  --root-marker diamond \
  --root-marker-color '#0072B2' \
  --legend no \
  --transparent yes
```

## Layout geometry, packing, and angular sectors

`--layout` selects one of eight geometries: `rectangular`, `slanted`,
`cladogram`, `circular`, `radial`, `unrooted`, `spiral`, or `fractal`.
Geometry is independent of `--tip-spacing uniform|label-aware` and, where
supported, `--subtree-packing standard|tidy`.

![NWKIT drawing-layout gallery](nwkit_draw_layout_gallery.png)

The 7.2-inch gallery pairs a labelled 10-tip example with the same
configuration at 100 tips, then compares calibration constraints, a dated tree
with node-age intervals, raw topology/age samples, and topology-stratified path
envelopes in one row. All text is 8 pt Helvetica. It can be regenerated from
the source repository with
`python scripts/make_draw_layout_gallery.py --output-prefix PATH`.

```bash
# A complete circular phylogram
nwkit draw -i tree.nwk -o circular.svg \
  --layout circular \
  --tip-label-position branch-end

# The same circular geometry as an upper-half fan
nwkit draw -i tree.nwk -o fan.svg \
  --layout circular \
  --angular-span 180 \
  --angular-center 90 \
  --tip-label-position branch-end

# A compact, label-aware rectangular phylogram
nwkit draw -i tree.nwk -o tidy.svg \
  --layout rectangular \
  --subtree-packing tidy \
  --tip-spacing label-aware \
  --tip-label-wrap auto
```

`--angular-span` accepts values greater than zero through 360 for `circular`
and `radial`. `--angular-center` uses 0 degrees for right, 90 for up, 180 for
left, and 270 for down. When `--figure-height` is omitted, the height is
calculated from the occupied sector and measured labels; an upper semicircle
therefore does not reserve an unused lower half-plane.

Tidy packing preserves topology and root-to-node depth while allowing branches
and terminal labels at disjoint depths to use the same perpendicular space.
Consequently, physical tip coordinates can differ from traversal order.
Circular tidy packing places the complete-circle seam beyond the compacted
coordinate extrema, and spiral packing uses a non-folding band narrower than
the pitch between turns; both mappings are checked for branch-pair crossings
in ordinary-sized output.

For `radial --depth-guide`, a complete circle receives concentric rings and a
sector receives matching concentric arcs. `--layout-report report.json`
records resolved dimensions, automatic collapsing, label wrapping, annotation
collisions, figure-boundary fitting, `branch_crossing_count`, and whether the
bounded branch-crossing audit was complete. If a dense figure still contains collisions, increase
`--figure-width`, use `--tip-label-wrap auto --tip-spacing label-aware`,
suppress individual labels, or reduce annotation density.

For a large overview figure, `--max-visible-tips INT` automatically collapses
clades in a drawing-only copy until no more than that number of tips remains
visible. It never changes the input tree. `--collapse-label` controls the
summary labels attached to the collapsed clades.

## MCMCtree constraints, dated trees, and DensiTree views

`nwkit draw` reads a PAML header-bearing treefile, `FigTree.tre`, the annotated
species-tree block in MCMCtree's main output, or a standard NHX dated tree.
Point, bounded, lower-only, and upper-only calibration labels are normalized
and displayed at their constrained nodes by default. Control this layer with
`--time-constraints auto|yes|no`.

MCMCtree/FigTree node-age intervals are also displayed automatically. In
branch-length-aware Cartesian layouts they are placed on the time direction;
in spatial layouts internal intervals follow the local depth direction and the
root interval is printed explicitly. Use
`--time-credible-intervals auto|yes|no` to control this layer. In Cartesian
layouts, saved horizontal axis limits expand to include interval endpoints
that extend beyond node positions, including an older root-age endpoint.

To visualize the posterior rather than only its summary, provide the original
fixed topology and MCMCtree's `mcmc.txt`:

```bash
nwkit draw -i species.trees \
  --mcmctree-posterior mcmc.txt \
  --densitree both \
  --posterior-point mean \
  --posterior-ci hpd \
  --densitree-ci-level 0.95 \
  --layout circular --angular-span 180 \
  --tip-label-position branch-end \
  --branch-length-unit Ma \
  -o posterior.svg
```

The modes are:

- `none`: draw the posterior point tree and its node-age intervals only;
- `all`: overlay every retained posterior time tree;
- `ci`: draw an empirical envelope containing the requested central fraction
  of whole sampled paths for each corresponding posterior branch; and
- `both`: combine the individual trees and branch envelopes.

An MCMCtree age table varies ages on one fixed topology. To display topology
variation as well, provide a posterior or bootstrap multi-Newick collection
against a reference tree:

```bash
nwkit draw -i consensus.nwk \
  --densitree-trees posterior.trees \
  --densitree all \
  --layout slanted \
  -o topology-posterior.svg
```

The reference fixes taxon positions and the root coordinate. Incompatible
sampled clades are therefore visible as alternative, potentially crossing
connections from one common root rather than being reordered into an
apparently identical tree or acquiring a detached root. Tree-collection
overlays support `rectangular`, `slanted`, `cladogram`, `circular`, `radial`,
and `spiral`.

With `ci` or `both`, multi-Newick samples are first stratified by their complete
rooted topology. Corresponding branches are enveloped only within a topology,
so a polygon never fills the unsupported space between discrete topological
alternatives. Opacity is scaled by the square root of each topology's sample
frequency relative to the most frequent topology.

Within each topology, complete branch paths are ranked by their maximum
geometric displacement from the median path. Segment-wise padded hulls enclose
at least the fraction requested by `--densitree-ci-level`; unlike pointwise
quantiles, this retains whole sampled paths. The result is an empirical,
branchwise path envelope, not a joint credible region for the complete tree or
its topology. Fixed-topology MCMCtree age samples additionally support
`unrooted`; `cladogram` and `fractal` do not convey their time variation.

`--posterior-burnin` and `--posterior-thin` select retained rows or trees
explicitly. Without thinning, `all` draws every retained sample. Opacity and
color are controlled independently for individual trees and CI polygons with
`--densitree-alpha`, `--densitree-color`, `--densitree-ci-alpha`, and
`--densitree-ci-color`. The layout report records the mode, sample count,
path-coverage level, topology-group frequencies and opacities, and branchwise
interpretation.

## Other options

- `--image-format auto|pdf|png|svg`: infer the output format from `--outfile` or set it explicitly
- `--ladderize yes|no`: ladderize the tree before drawing
- `--species-overlap-node-plot yes|no|auto`: control speciation/duplication node markers
- `--trait PATH`: optional TSV used for tip-label coloring
- `--group-by COLUMN`: trait column used for coloring tip labels
- `--trait-palette NAME`: Matplotlib colormap used for trait-group colors
- `--support-labels yes|no`: enable or disable support labels
- `--support-min FLOAT`: show only support labels at or above the threshold
- `--tip-badge-property PROPERTY`: display a tip property as a colored badge
- `--tip-badge-missing-label TEXT`: show an explicit badge when the selected tip property is absent or empty
- `--node-pie-properties PROP1,PROP2,...`: draw normalized numeric node properties as pie sectors
- `--node-pie-target root,intnode,leaf|all`: select which node classes receive probability pies
- `--node-pie-leaf-filter PROPERTY:OP:VALUE`: restrict leaf pies without suppressing eligible root and internal pies
- `--node-label-property PROPERTY`: print a property beside selected nodes
- `--node-label-target root,intnode,leaf|all`: select node classes; use the
  `name` property to print ordinary Newick node labels
- `--node-label-filter PROPERTY:OP:VALUE`: filter property labels
- `--node-label-decimals INT`: set decimal places for numeric property labels
- `--node-label-prefix TEXT`: prepend text to displayed node-property values
- `--property-color VALUE=COLOR`: assign categorical or property colors; may be repeated
- `--root-marker none|circle|diamond`: mark the displayed root
- `--figure-width`, `--figure-height`, `--label-panel-width`: control panel dimensions in inches
- `--font-size`, `--font-family`: control label typography
- `--branch-color`, `--terminal-branch-color`: control branch colors
- `--tip-label-position aligned|branch-end`: control tip-label alignment
- `--tip-track PROPERTY`: add a categorical or continuous tip-annotation track; may be repeated
- `--tip-track-type auto|categorical|continuous`: set the shared interpretation of tip-track values
- `--branch-color-property PROPERTY`: map a categorical Newick/NHX branch property to color
- `--branch-width-property PROPERTY`: map a numeric Newick/NHX branch property to width
- `--branch-width-range MIN,MAX`: set the displayed width range for a branch-width property
- `--scale-bar none|auto|FLOAT`: add an exact scale where branch-length segments are directly measurable
- `--layout rectangular|slanted|cladogram|circular|radial|unrooted|spiral|fractal`: select geometry
- `--subtree-packing standard|tidy`: select supported subtree placement independently of geometry
- `--tip-spacing uniform|label-aware`: allocate rows or angles uniformly or from measured annotations
- `--tip-label-wrap none|auto|taxonomy|INT`: wrap display labels without changing Newick names
- `--angular-span`, `--angular-center`: set circular or radial sector extent and orientation
- `--depth-guide none|auto|FLOAT`: show cumulative root-to-node depth where a scale bar would be misleading
- `--max-visible-tips INT`: collapse clades only in the drawing copy to bound the number of displayed tips
- `--time-constraints auto|yes|no`: show normalized MCMCtree calibration labels
- `--time-credible-intervals auto|yes|no`: show node-age interval whiskers or root labels
- `--mcmctree-posterior PATH`: reconstruct posterior time trees from `mcmc.txt`
- `--densitree-trees PATH`: overlay topology- and branch-length-varying trees from a multi-Newick collection
- `--densitree none|all|ci|both`: show posterior trees, topology-stratified empirical path envelopes, or both
- `--collision-policy resolve|warn|error|ignore`: control unresolved annotation and geometry findings
- `--layout-report PATH`: write a machine-readable drawing-quality report
- `--legend yes|no`: enable or suppress legends
- `--transparent yes|no`: use a transparent output background

The trait table uses the shared `leaf_name`, missing-value, and unmatched-row rules described in [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions).

## Display branch IDs for ASR regime maps

In the development checkout (not yet in a published package release), `branch_id`
is a computed label property. It uses the same input-tree IDs as `nwkit nwk2table`
and `nwkit asr`, including root 0:

```sh
nwkit draw -i tree.nwk --input-rooted yes -o branch-ids.svg \
  --node-label-property branch_id --node-label-target all \
  --node-label-prefix 'ID=' --support-labels no \
  --species-overlap-node-plot no --figure-width 6 --figure-height 2.5
```

These IDs are shown as integers regardless of `--node-label-decimals`. They are
computed before display ladderization and collapse, replacing any NHX property
named `branch_id` for the drawing. A collapsed clade retains its original root
ID; hidden descendants are not shown. Node-label targets, prefixes, and filters
also apply to computed IDs. Rebuild the mapping if the actual input tree changes.

See [the ASR branch-ID workflow](nwkit-asr#find-branch-ids-before-assigning-regimes)
for exporting the corresponding table and preparing `--regime-map`.

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for phylogenetic visualization. This paper describes ETE 3; NWKIT uses ETE 4 and adds its own layout and reporting features.
- Zmasek, C.M.; Eddy, S.R. (2001). [ATV: display and manipulation of annotated phylogenetic trees](https://doi.org/10.1093/bioinformatics/17.4.383). *Bioinformatics* 17:383–384. Format background for drawing annotated phylogenetic trees.
