## Overview

`nwkit mul-reconcile` ranks GRAMPA-style auto-/allopolyploid hypotheses by exact
minimum duplication-plus-loss (D+L) reconciliation. It searches a duplicated
species clade (H1) and a second-parent attachment (H2), always including the
singly labeled baseline. This is parsimony, not an event posterior or a
calibrated test of polyploidy.

## Basic use

```sh
nwkit mul-reconcile --species-tree '((A,X),B);' \
  --infile '((a_A,x1_X),(b_B,x2_X));' --species-regex '^.*_([^_]+)$' \
  --h1 X --h2 B --outfile scores.tsv --report mappings.tsv \
  --check-out checks.tsv --tree-out best.nwk --model-out model.json
```

For a collection of rooted gene trees, use `--infile rooted_genes.nwk`.
Both gene and species trees must be rooted and strictly binary. Gene tip names
and singly labeled species tip names must be unique. Use the shared species
parser, `--species-regex`, or `--species-map-tsv` to map gene tips to species.
Branch lengths and internal labels do not affect D+L scores. Unmatched species,
polytomies, and explicit unrooted declarations fail; trees are not silently
pruned, resolved, or rerooted.

## Hypotheses and exact score

H1's subtree is copied as a new sibling of H2. H2 cannot be strictly below H1;
H1=H2 represents autopolyploidy, otherwise the placement is allopolyploid.
Selectors accept tip names, exact monophyletic comma-separated species sets,
or one-based postorder internal numbers. Space separates multiple selectors;
omission searches all admissible nodes. Numeric species labels, `<n>` tip
labels, and names ending in `+` or `*` are reserved in search mode.

`--multree yes` instead accepts a supplied binary MUL-tree with repeated,
identical species tip names. It disables H1/H2 generation and supports more
general copy topologies, but does not infer a multi-event history.

For a fixed leaf-copy assignment, gene nodes map to child LCAs. A node is a
duplication if its map equals either child map. Child-edge losses are
`depth(child_map) - depth(parent_map) - 1 + duplication`; mapped gene-root
depth contributes ancestral losses. All species-tree edges have unit scoring
length. Dynamic programming finds the exact minimum and retains ties without
GRAMPA's collapsed-group assignment heuristics. All hypotheses use all genes.

## Outputs and safety

- The primary score TSV retains modern GRAMPA column names and adds hypothesis
  kind. Candidate IDs are run-local, not stable biological identifiers.
- `--report` exports every optimal assignment for the first best candidate,
  including annotated Newick maps and explicit `node.maps` JSON with node
  indices, duplications, child-edge losses, and gene-root losses.
- Equal scores sort by candidate ID, preferring baseline ID 0 in a tie. Every
  tied candidate remains in the score table and JSON `best_hypotheses`.
- `--check-out` reports ambiguous tips, assignment combinations, optimum counts,
  and solver state pairs. Its `groups`/`fixed` diagnostics do not reproduce
  GRAMPA's collapsed-group counts.
- `--tree-out` saves the first best species hypothesis; `--model-out` records
  scores, method, tie handling, filtering policy, and limitations.

`--max-candidates`, `--max-state-pairs` per gene/candidate, and `--max-maps` per
reported gene bound resources. Exceeding a bound fails before output replacement;
mappings are not silently truncated. Without a detailed report, the map limit
does not limit scoring. Related outputs are staged together and cannot overwrite
declared inputs. Only the primary TSV supports stdout.

## Interpretation and validation

The method conditions on roots and topologies, omitting sequence likelihood,
ILS, HGT, and rooting uncertainty. Lower D+L does not establish WGD or identify
a real donor. Ordinary single-label event mapping for contrasts/regression uses
[`reconcile`](https://github.com/kfuku52/nwkit/wiki/nwkit-reconcile), whose loss
objective excludes the additional gene-root term.

[Reference and exhaustive checks](https://github.com/kfuku52/nwkit/blob/master/docs/validation/MUL_RECONCILE_VALIDATION.md)
include the original GRAMPA program and its own LCA scoring function. In one
whole-root auto example, exact enumeration gives 13 versus the original grouped
heuristic's 15. This is a verified intentional difference, not a claim of
identical scores for every GRAMPA run.

See the [full command guide](https://github.com/kfuku52/nwkit/blob/master/docs/guides/MUL_RECONCILE.md)
for schemas and algorithm details. The method follows
[Thomas et al. (2017)](https://pubmed.ncbi.nlm.nih.gov/28419377/) and the
[GRAMPA documentation](https://gwct.bio/grampa/readme.html).
