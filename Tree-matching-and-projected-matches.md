## Why tree matching needs an explicit rule

Related phylogenetic trees may differ in topology, root, or taxon sampling. A node number or traversal position therefore does not identify the same biological branch across trees. NWKIT instead describes a branch by either:

- a rooted descendant clade (`--match-basis clade` or `diff --comparison rooted`), or
- a canonical, root-independent edge split (`--match-basis split` or `diff --comparison unrooted`).

These rules are shared by `transfer`, `compose`, and `diff`. Root transfer uses the corresponding root-split rule.

## Exact mode

`--taxon-mode exact` requires identical, unique tip-label sets. A clade or split present once in each tree is an `exact_match`; a key absent from the other tree is unmatched. Different topologies are allowed, but they naturally produce unmatched clades or splits.

## Intersection mode

`--taxon-mode intersection` forms correspondence keys from the tips shared by both trees. NWKIT calls the result a `projected_match` when it is unique in both trees. “Projected” is deliberate: uniqueness after unshared taxa are ignored does not prove that the original branches are identical.

![Two pairs of rectangular phylogenetic trees showing a unique projected match and an ambiguous projection in which two target branches collapse onto the same shared-tip key.](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/projected-match-phylogenetic-trees.svg)

*Figure 1. Unique and nonunique shared-tip projections. (A) Target branch `eT` and source branch `eS` have different original descendant-tip sets but each uniquely projects to `{A,B}`, producing a `projected_match`. (B) The target branches immediately ancestral and descendant to the divergence of target-only tip `X` both project to `{A,B}`. Because the target correspondence is not unique, NWKIT reports `target_projection_not_unique` and selects neither branch.*

## Examples

### Command

```
nwkit transfer \
  --infile target.nwk \
  --infile2 source.nwk \
  --taxon-mode intersection \
  --name yes \
  --target intnode \
  --report transfer.tsv \
  --outfile output.nwk
```

### Input

#### target.nwk

```
((A:1,(B:1,X:1):1):1,(C:1,D:1):1);
```

#### source.nwk

```
((A:1,(B:1,Y:1):1)ABY:1,(C:1,D:1):1);
```

### Output

#### output.nwk

```
((A:1,(B:1,X:1):1)ABY:1,(C:1,D:1):1);
```

#### transfer.tsv

The relevant report fields are:

```tsv
target_taxa	shared_descendant_taxa	source_taxa	match_status	status	reason
A,B,X	A,B	A,B,Y	projected_match	transferred	matching_descendant_taxa
```

The target branch subtending `{A,B,X}` and the source branch subtending `{A,B,Y}` both project to `{A,B}`. Because each projected key occurs once in its tree, NWKIT transfers the name but continues to label the correspondence `projected_match`.

### A nonunique projection: neither side of X is selected

```
Target: (((A,B),X),(C,D));

             branch 1 subtends {A,B}
             branch 2 subtends {A,B,X}

After X is ignored, both branch 1 and branch 2 project to {A,B}.

Source: ((A,B),(C,D));
```

NWKIT does not choose either the edge immediately ancestral to the divergence of X or the descendant edge leading to `{A,B}`. The target projection is nonunique, so both candidate correspondences are withheld and the report reason is `target_projection_not_unique`. The analogous source-side condition is `source_projection_not_unique`.

## Ambiguity and usability checks

Projected matching is accepted only when its key is informative and unique:

- tip labels must be nonempty and unique within each tree;
- the trees must share tips;
- an internal clade needs at least two shared descendant tips;
- a projected internal clade containing every shared tip is not used;
- a projected split must have at least one shared tip on each side;
- the projected key must identify exactly one candidate in both trees.

Otherwise the match is reported as `ambiguous` or `unmatched`, with a machine-readable reason such as `fewer_than_two_shared_descendant_taxa`, `projection_contains_all_shared_taxa`, `target_projection_not_unique`, `source_projection_not_unique`, or `clade_absent_from_source`.

For `root --method transfer --taxon-mode intersection`, any singleton wrapper around the source root is collapsed first. The promoted source root must then have two children and define a usable split on at least two shared tips. Exactly one target edge must reproduce that projected split. Zero candidates fail as unmatched; multiple candidates fail as ambiguous. Target-only tips are retained.

## What may be transferred through a projection

A projected match is evidence of shared-tip equivalence, not original-edge identity. NWKIT therefore applies field-specific safeguards:

| Operation or value | Default behavior for a unique projected match |
| --- | --- |
| `diff` | Report as projected and set `transferable` to false |
| node name | Transfer under `compatible-only` policy |
| arbitrary NHX property | Transfer under `compatible-only` policy |
| support | Reject unless `--allow-projected-values yes` |
| branch length | Reject unless `--allow-projected-values yes` |
| root split | Transfer only when exactly one target edge qualifies |
| any requested value under `--policy strict` | Reject because the match is not exact |

Opting in to projected support or length does not convert the match to exact. The report continues to label it `projected_match` and `projection_only=true`.

## Bifurcating root edges and value resolution

A bifurcating root represents one unrooted edge as two root-child branches.
When `transfer` or `compose` aligns trees with different roots, NWKIT resolves
that two-branch representation explicitly instead of depending on traversal
order. Support values, internal names, and NHX properties remain associated
with their original unrooted splits.

By default, one source annotation is copied to both target halves, equal source
annotations are treated as one value, and conflicting annotations follow the
source half with the same projected descendant taxa. Branch lengths use the
source edge total while preserving the target root-position ratio; a
zero-length target root edge is split equally.

Use repeatable `--root-edge-policy TARGET_PROPERTY=POLICY` options to override
the default for a target property:

| Policy | Effect |
| --- | --- |
| `auto` | Use the annotation default, or `edge-total` for branch length |
| `skip` | Leave the target root edge unchanged |
| `equal-only` | Accept only a unique annotation or equal source annotations |
| `matching-side` | Follow the source half with matching projected descendant taxa |
| `mean`, `min`, `max` | Reduce numeric source annotations |
| `edge-total` | Apply the source-edge-total rule to branch length |

`*` may be used as a fallback target property. Invalid property/policy
combinations are rejected. Transfer and composition reports record the policy,
resolution, candidate count, and candidate values so root-edge handling is
auditable.

The same split-based annotation preservation is used when `nwkit root` applies
`midpoint`, `outgroup`, `mad`, `mv`, `reconciliation`, `taxonomy`, or
`transfer` rooting.

## Recommended workflow

1. Run `nwkit diff --taxon-mode intersection` to inspect shared tips, projected keys, and ambiguity.
2. Use `--report` with `transfer` or `compose` so every requested value has a recorded outcome and reason.
3. Prefer `--match-basis split` when rooting differs and the intended correspondence is an unrooted edge.
4. Use `--policy strict` when only full-tip exact matches are scientifically acceptable.
5. Treat `--allow-projected-values yes` as an explicit analytical assumption and retain the report with the result.
