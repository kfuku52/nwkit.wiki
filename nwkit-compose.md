## Overview

`nwkit compose` starts from a target topology and independently obtains the root, node names, support values, branch lengths, and arbitrary NHX properties from related trees. This makes the origin of each component explicit without manual Newick editing or a study-specific merge script.

The target tree is read from `--infile` or standard input. Each source is optional, but at least one must be supplied:

- `--root-source PATH`
- `--name-source PATH`
- `--support-source PATH`
- `--length-source PATH`
- `--property-source SOURCE@PATH`
- `--property-source SOURCE=TARGET@PATH`

`--property-source` may be repeated. The `SOURCE=TARGET` form renames the property in the composed tree.

![Three phylogenetic source trees provide a target topology, internal node names, and branch lengths that are combined into one auditable output tree.](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/compose-phylogenetic-trees.svg)

*Figure 1. Composing selected evidence from related phylogenetic trees. The target tree remains the organizing topology, while corresponding branches receive node names and branch lengths from their declared sources. The optional report records the provenance and match status of every requested value. Rooting, support values, and arbitrary NHX properties can be composed by the same mechanism.*

## Examples

### Command

```
nwkit compose \
  --infile topology.nwk \
  --name-source node_names.nwk \
  --length-source dated_lengths.nwk \
  --report composition.tsv \
  --outfile composed.nwk
```

### Input

#### topology.nwk

```
((A:1,B:1):1,(C:1,D:1):1);
```

#### node_names.nwk

```
((A:1,B:1)AB:1,(C:1,D:1)CD:1)R;
```

#### dated_lengths.nwk

```
((A:2,B:3):4,(C:5,D:6):7);
```

### Output

#### composed.nwk

```
((A:2,B:3)AB:4,(C:5,D:6)CD:7)R;
```

The topology comes from `topology.nwk`, node names come from `node_names.nwk`, and branch lengths come from `dated_lengths.nwk`. The optional `composition.tsv` report records the source and match used for every requested value.

The target topology remains the organizing tree. When supplied, the root source is applied first, followed by names, support, lengths, and property sources. Later requests can therefore be audited against the already composed target.

## JSON manifest

For a version-controlled analysis, the same sources can be declared in a JSON manifest:

```json
{
  "root": "rooted.nwk",
  "name": "node_names.nwk",
  "support": "bootstrap.nwk",
  "length": "dated_lengths.nwk",
  "properties": [
    {
      "path": "states.nwk",
      "source": "state",
      "target": "asr_state",
      "target_class": "all",
      "format": "auto"
    }
  ]
}
```

Paths in a manifest are resolved relative to the manifest file. Run it with:

```
nwkit compose --infile topology.nwk --manifest composition.json \
  --report composition.tsv --outfile composed.nwk
```

Direct command-line sources take precedence over the corresponding root, name, support, or length entry in the manifest. Command-line property sources are appended to manifest property sources.

A manifest can also contain a top-level `root_edge_policies` object. A custom
`properties` entry may set its own `root_edge_policy`. For that property, the
precedence order is the top-level manifest policy, the property-entry policy,
and finally the command-line `--root-edge-policy` override.

## Matching and safety

The default `--taxon-mode exact` requires identical tip sets. `--taxon-mode intersection` permits unique shared-tip projections. `--match-basis clade` uses rooted descendant clades for non-root values, while `--match-basis split` uses root-independent edge splits. Root composition always matches the source root split.

Under the default `--policy compatible-only`, incompatible requests are skipped and retained in the report. Names and arbitrary properties may use a unique projected match; projected support and branch lengths require `--allow-projected-values yes`. `--policy strict` requires exact matches for every requested value and fails the composition otherwise.

See [Tree matching and projected matches](https://github.com/kfuku52/nwkit/wiki/Tree-matching-and-projected-matches) before composing trees with different taxon sets.

For example, this command reduces conflicting root-edge support values by
their mean while applying the source-edge-total rule to branch lengths:

```bash
nwkit compose --infile topology.nwk \
  --support-source bootstrap.nwk \
  --length-source chronogram.nwk \
  --match-basis split \
  --root-edge-policy support=mean \
  --root-edge-policy length=edge-total \
  --report composition.tsv \
  --outfile combined.nwk
```

See [Bifurcating root edges and value resolution](https://github.com/kfuku52/nwkit/wiki/Tree-matching-and-projected-matches#bifurcating-root-edges-and-value-resolution)
for all policies and their default behavior. `compose` changes the target
rooting only when `--root-source` is supplied.

## Composition report and audit

`--report PATH` writes per-source, per-node rows containing the original target and source taxon sets, match basis and status, previous and transferred values, projection policy, outcome, and reason. Root-transfer rows record the shared split separately. Root-edge rows also retain the ambiguity policy, resolution, candidate count, and all candidate values.

`--audit PATH` additionally appends a command-level JSON Lines record with arguments, file and stream hashes, interpretation settings, messages, warnings, execution status, and NWKIT version. The TSV explains biological mapping decisions; the JSONL record explains how the command was executed. See [Provenance audit records](https://github.com/kfuku52/nwkit/wiki/Provenance-audit-records).

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for tree structure and annotation manipulation. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
- Zmasek, C.M.; Eddy, S.R. (2001). [ATV: display and manipulation of annotated phylogenetic trees](https://doi.org/10.1093/bioinformatics/17.4.383). *Bioinformatics* 17:383–384. Format background for the annotated-tree properties used by this command.
