## Overview

`nwkit reconcile` maps every node of a rooted gene tree to a rooted
species tree. It writes an auditable TSV used by `nwkit contrast` and raw-input
`nwkit regress`, and by experimental `nwkit radte` dating; reconciliation itself
does not estimate ages or expression contrasts, or fit the regression.

## Basic use

```sh
nwkit reconcile \
  --infile gene_tree.nwk \
  --species-tree species_tree.nwk \
  --event-source lca \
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

GeneRax output can be used directly with `--event-source nhx` when its NHX
annotations and the matching labelled species tree are retained. GeneRax is
not required: plain rooted Newick trees can use `lca`.

## Important output fields

The TSV records stable SHA-256 clade identifiers rather than relying on
traversal-order node numbers. Important fields include:

- `gene_clade_id`: gene-tree node key;
- `event_type`: `leaf`, `speciation`, `duplication`, `transfer`, or
  `unresolved`; leaf rows document terminal mappings and are not contrast
  eligible;
- `species_event_id`: mapped species-tree node for a speciation;
- numerator and denominator species-event IDs, fixing contrast orientation;
- `lineage_clade_id`: gene-lineage segment separated by duplication or
  transfer boundaries;
- `eligible`: whether the node defines a usable reconciled speciation
  contrast; and
- coverage counts, fractions, and `coverage_status` for both daughter clades.

Ancient duplication can make several gene-tree speciation nodes share one
`species_event_id`. That is expected. They remain separate expression
contrasts downstream, while `nwkit regress --event-weighting event` prevents the
repeated species event from becoming pseudoreplication.

Use `--unmatched error` for production analyses. `warn` and `ignore` are useful
only when deliberate pruning or incomplete mappings are being audited.

LCA output includes duplication and below-gene-root loss counts; see the
[reconciliation export guide](https://github.com/kfuku52/nwkit/blob/master/docs/guides/RECONCILIATION_EXPORTS.md).
For GRAMPA-style auto-/allopolyploid hypotheses, use
[`nwkit mul-reconcile`](https://github.com/kfuku52/nwkit/wiki/nwkit-mul-reconcile)
instead. It searches multiply labeled species trees and minimizes D+L including
gene-root losses. Its score/detail tables are not replacements for this
command's contrast/regression reconciliation TSV.

For dating, pass the complete table to
[`nwkit radte`](https://github.com/kfuku52/nwkit/wiki/nwkit-radte) with
`--reconciliation reconciliation.tsv`, the same rooted gene tree, and a dated
species tree. Gene speciation nodes mapped to one species event share one age.
RADTE currently supports resolved duplication/loss events and rejects transfers.

See also [`nwkit contrast`](https://github.com/kfuku52/nwkit/wiki/nwkit-contrast),
[`nwkit regress`](https://github.com/kfuku52/nwkit/wiki/nwkit-regress), and the
[full reconciled workflow specification](https://github.com/kfuku52/nwkit/blob/master/docs/guides/PHYLOGENETIC_REGRESSION.md).

## References

- Page, R.D.M. (1994). [Maps Between Trees and Cladistic Analysis of Historical Associations among Genes, Organisms, and Areas](https://doi.org/10.1093/sysbio/43.1.58). *Systematic Biology* 43:58–77. Methodological foundation for gene-tree/species-tree reconciliation.
- Chen, K.; Durand, D.; Farach-Colton, M. (2000). [NOTUNG: A Program for Dating Gene Duplications and Optimizing Gene Family Trees](https://doi.org/10.1089/106652700750050871). *Journal of Computational Biology* 7:429–447. Related reconciliation software and gene-duplication analysis; not a required backend for native NWKIT reconciliation.
