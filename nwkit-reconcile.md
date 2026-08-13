# `nwkit reconcile`

`nwkit reconcile` maps every internal node of a rooted gene tree to a rooted
species tree. It writes an auditable TSV used by `nwkit contrast` and raw-input
`nwkit pgls`; it does not estimate expression contrasts or fit the regression.

## Basic use

```sh
nwkit reconcile \
  --infile gene_tree.pruned.nhx \
  --species-tree species_tree.nwk \
  --event-source nhx \
  --species-map-tsv gene_to_species.tsv \
  --tree-id OG000001 \
  --outfile reconciliation.tsv
```

Both trees must be rooted and strictly bifurcating. Gene tips are mapped to
species by the default `GENUS_SPECIES[_...]` parser, a custom
`--species-regex`, or an explicit `--species-map-tsv`. Use a non-empty,
stable `--tree-id` when outputs from multiple families will be combined.

## Event sources

- `--event-source lca` performs LCA reconciliation and classifies speciation
  and duplication events under a duplication-loss interpretation.
- `--event-source nhx` reads GeneRax-style `S`, `D`, and `H` annotations.
  A valid `S` placement is authoritative, including when transfer makes the
  descendant-species LCA misleading. Unknown, ambiguous, or conflicting
  placements are reported rather than silently replaced.
- `--event-source species-overlap` is an explicit overlap heuristic and should
  be treated as a sensitivity method rather than a full reconciliation model.

Thus a GeneRax output tree can be used directly when its NHX annotations and
the matching labelled species tree are retained. GeneRax is not required:
plain rooted trees can use `lca`.

## Important output fields

The TSV records stable SHA-256 clade identifiers rather than relying on
traversal-order node numbers. Important fields include:

- `gene_clade_id`: gene-tree node key;
- `event_type`: `speciation`, `duplication`, `transfer`, or `unresolved`;
- `species_event_id`: mapped species-tree node for a speciation;
- numerator and denominator species-event IDs, fixing contrast orientation;
- `lineage_clade_id`: gene-lineage segment separated by duplication or
  transfer boundaries;
- `eligible`: whether the node defines a usable reconciled speciation
  contrast; and
- coverage counts, fractions, and `coverage_status` for both daughter clades.

Ancient duplication can make several gene-tree speciation nodes share one
`species_event_id`. That is expected. They remain separate expression
contrasts downstream, while `nwkit pgls --event-weighting equal` prevents the
repeated species event from becoming pseudoreplication.

Use `--unmatched error` for production analyses. `warn` and `ignore` are useful
only when deliberate pruning or incomplete mappings are being audited.

See also [`nwkit contrast`](https://github.com/kfuku52/nwkit/wiki/nwkit-contrast),
[`nwkit pgls`](https://github.com/kfuku52/nwkit/wiki/nwkit-pgls), and the
[full reconciled workflow specification](https://github.com/kfuku52/nwkit/blob/master/RECONCILED_CONTRASTS.md).
