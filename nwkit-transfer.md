## Overview

`nwkit transfer` maps information from a source tree (`--infile2`) onto a target tree (`--infile`). The target topology is retained. Nodes are matched by their biological content rather than traversal position.

Transferable fields are:

- `--name yes`: node names
- `--support yes`: support values
- `--length yes`: branch lengths
- `--property KEY`: an arbitrary NHX property, without renaming it
- `--property-map SOURCE=TARGET`: an arbitrary NHX property, renamed on output

`--target all|root|leaf|intnode` selects the target node class. Multiple `--property` and `--property-map` options may be supplied. `--fill` assigns a fallback value when a correspondence or requested source value is absent.

## Examples

### Command

```
nwkit transfer \
  --infile target.nwk \
  --infile2 names.nwk \
  --name yes \
  --target intnode \
  --report name-transfer.tsv \
  --outfile output.nwk
```

### Input

#### target.nwk

```
((A:1,B:2):3,(C:4,D:5):6);
```

#### names.nwk

```
((A:0.1,B:0.2)clade_AB:0.3,(C:0.4,D:0.5)clade_CD:0.6)root;
```

### Output

#### output.nwk

```
((A:1,B:2)clade_AB:3,(C:4,D:5)clade_CD:6)root;
```

The target topology and branch lengths are retained, while the three internal names are taken from `names.nwk`. `name-transfer.tsv` records each exact match and transferred value.

## Exact matches

The default `--taxon-mode exact` requires the source and target to have identical, unique tip labels. `--match-basis clade` matches rooted descendant-tip sets. `--match-basis split` instead matches canonical, root-independent edge splits and is useful when the trees have different roots.

### Transfer arbitrary properties

```
nwkit transfer \
  --infile target.nwk \
  --infile2 annotated_source.nwk \
  --property event \
  --property-map posterior=node_posterior \
  --outfile annotated_target.nwk
```

## Different tip sets and projected matches

`--taxon-mode intersection` compares the trees after restricting correspondence keys to their shared tips. A correspondence that is unique only in these induced trees is reported as `projected_match`, not `exact_match`.

```
nwkit transfer \
  --infile target.nwk \
  --infile2 source.nwk \
  --taxon-mode intersection \
  --name yes \
  --report transfer.tsv \
  --outfile output.nwk
```

Projected matching never guesses between multiple candidate branches. If removing an unshared tip makes two branches produce the same key, the match is `ambiguous` and neither branch is selected. See [Tree matching and projected matches](https://github.com/kfuku52/nwkit/wiki/Tree-matching-and-projected-matches) for diagrams, exact rules, and report fields.

## Safety policy

Under the default `--policy compatible-only`:

- node names and arbitrary NHX properties may pass through a unique projected match;
- support and branch lengths do not pass through a projected match unless `--allow-projected-values yes` is supplied;
- ambiguous and unmatched requests are skipped and recorded in `--report`.

Support and length are restricted because a shared-tip projection does not establish that the original branches are identical. Opt in only when shared-tip equivalence is sufficient for the intended analysis:

```
nwkit transfer \
  --infile target.nwk \
  --infile2 support_source.nwk \
  --taxon-mode intersection \
  --support yes \
  --allow-projected-values yes \
  --report support-transfer.tsv \
  --outfile output.nwk
```

`--policy strict` requires every requested value to have an exact match and a source value. It rejects projected, ambiguous, unmatched, and missing-value requests.

## Bifurcating root-edge values

When different rootings make one unrooted edge appear as two root-child
branches, repeatable `--root-edge-policy TARGET_PROPERTY=POLICY` options
control how names, support, lengths, and NHX properties are resolved. For
example:

```bash
nwkit transfer --infile target.nwk --infile2 rerooted-source.nwk \
  --support yes --match-basis split \
  --root-edge-policy support=mean \
  --report transfer.tsv --outfile supported.nwk
```

See [Bifurcating root edges and value resolution](https://github.com/kfuku52/nwkit/wiki/Tree-matching-and-projected-matches#bifurcating-root-edges-and-value-resolution)
for the defaults, supported policies, branch-length rule, and report fields.

## Transfer report

`--report PATH` writes one TSV row per target-node/property request. Important columns include:

- `target_taxa`, `source_taxa`, and `shared_descendant_taxa`
- `shared_split` and `match_basis`
- `match_status`: `exact_match`, `projected_match`, `ambiguous`, or `unmatched`
- `projection_only` and `projected_value_allowed`
- `source_value`, `previous_target_value`, and `output_value`
- `status` and `reason`
- shared, target-only, and source-only taxon counts

Keep this report with the output tree when the transfer is part of an analysis record.

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for tree traversal and node-property manipulation. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
- Zmasek, C.M.; Eddy, S.R. (2001). [ATV: display and manipulation of annotated phylogenetic trees](https://doi.org/10.1093/bioinformatics/17.4.383). *Bioinformatics* 17:383–384. Format background for the annotated-tree properties used by this command.
