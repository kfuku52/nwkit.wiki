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

## Command-line composition

```
nwkit compose \
  --infile topology.nwk \
  --root-source rooted.nwk \
  --name-source node_names.nwk \
  --support-source bootstrap.nwk \
  --length-source dated_lengths.nwk \
  --property-source state=asr_state@states.nwk \
  --report composition.tsv \
  --outfile composed.nwk
```

The target topology remains the organizing tree. The root source is applied first, followed by names, support, lengths, and property sources. Later requests can therefore be audited against the already composed target.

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

## Matching and safety

The default `--taxon-mode exact` requires identical tip sets. `--taxon-mode intersection` permits unique shared-tip projections. `--match-basis clade` uses rooted descendant clades for non-root values, while `--match-basis split` uses root-independent edge splits. Root composition always matches the source root split.

Under the default `--policy compatible-only`, incompatible requests are skipped and retained in the report. Names and arbitrary properties may use a unique projected match; projected support and branch lengths require `--allow-projected-values yes`. `--policy strict` requires exact matches for every requested value and fails the composition otherwise.

See [Tree matching and projected matches](https://github.com/kfuku52/nwkit/wiki/Tree-matching-and-projected-matches) before composing trees with different taxon sets.

## Composition report and audit

`--report PATH` writes per-source, per-node rows containing the original target and source taxon sets, match basis and status, previous and transferred values, projection policy, outcome, and reason. Root-transfer rows record the shared split separately.

`--audit PATH` additionally appends a command-level JSON Lines record with arguments, file and stream hashes, interpretation settings, messages, warnings, execution status, and NWKIT version. The TSV explains biological mapping decisions; the JSONL record explains how the command was executed. See [Provenance audit records](https://github.com/kfuku52/nwkit/wiki/Provenance-audit-records).
