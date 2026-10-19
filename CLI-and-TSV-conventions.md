## Overview

NWKIT uses shared conventions across subcommands so that pipelines do not need command-specific guesses about option spelling, standard streams, table keys, or node identifiers. Command-specific `--help` remains authoritative for options and columns unique to one command.

This page summarizes the [full CLI and TSV specification](https://github.com/kfuku52/nwkit/blob/master/docs/guides/CLI_TSV_CONVENTIONS.md),
including regression covariance schemas and related-output guarantees.

## CLI option names

- Canonical long options use kebab-case, for example `--species-map-tsv`, `--quoted-node-names`, and `--retain-per-clade`.
- Historical snake_case spellings remain accepted as compatibility aliases. Each use writes a deprecation warning to standard error with the canonical replacement. New documentation and scripts should use kebab-case.
- Boolean options take explicit `yes|no` values. `mcmctree --add-header` also accepts its historical value-less form.
- `-i/--infile`, `-o/--outfile`, and `-of/--outformat` mean the primary input, primary output, and Newick output format. Commands producing tables, text, images, or MCMCtree syntax do not expose `--outformat`.
- A secondary TSV decision record uses `--report` when one file is produced. Other metadata outputs use a descriptive noun followed by `-out`, such as `--tree-out`, `--model-out`, `--manifest-out`, and `--attribution-out`.

## Standard streams

`-` means standard input for a supported input option or standard output for the primary output. Only one input option may own standard input in a command; assigning `-` to two inputs is rejected with an error that names both options.

Auxiliary metadata and report outputs require file paths so that they cannot be mixed with the primary result stream. `intersection --seqout` is a second primary result and may use standard output only when `--outfile` names a file.

## Tree tip identities

Commands that match, compare, or otherwise address tips by name require unique,
non-empty tip labels. A quoted Newick label containing only whitespace is empty
for this validation; quoting does not turn it into a usable identifier.

## Tip-keyed TSV files

`annotate --table` and the `--trait` files used by `asr`, `draw`, `monophyly`, `sample`, and `skim` share this contract:

- The table must contain a key column named exactly `leaf_name`; it may appear in any column position.
- `leaf_name` values are exact tree leaf labels, must be non-empty, and must be unique. Values such as `001`, `NA`, `NaN`, and `null` are preserved as literal labels rather than inferred as numbers or missing data.
- Required command-specific columns must be present. Extra columns are retained where the command can use or report them.
- `--missing-values CSV` controls missing markers in non-key columns. The defaults are the empty string, `NA`, `NaN`, `nan`, `?`, `missing`, and `unknown`.
- `--unmatched warn|error|ignore` controls table-only rows and tree-only leaves. The default is `warn`.

`contrast --trait` uses the same exact `leaf_name` keys and missing-value
markers, but defaults to `--unmatched error`. Multiple rows per tip are
accepted with `--biological-id`; otherwise the required traits must be uniquely
defined per tip. See the [full tip-table contract](https://github.com/kfuku52/nwkit/blob/master/docs/guides/CLI_TSV_CONVENTIONS.md#tip-keyed-tsv-files).

## Specialized input TSV schemas

| Option or command | Required columns | Additional rules |
| --- | --- | --- |
| `--species-map-tsv` | `leaf_name`, and at least one of `species_label` or `taxonomy_query` | Every row must define at least one mapping value. |
| `image --species-name-tsv` | `leaf_name`, `species_name` | This is the legacy image-specific mapping; prefer `--species-map-tsv` for new workflows. |
| `rename --name-tsv` | `old_name`, `new_name` | Both values are non-empty and `old_name` is unique. |
| `--taxid-tsv` | `leaf_name`, `taxid` | `taxid` must be a non-missing integer. |
| `--weight-tsv` | `weight` | Weights are positive and finite. Optional `tree_id` values are unique, 1-based input-tree numbers; otherwise row order is used and the row count must equal the tree count. |
| `table2nwk` input | `branch_id`, `parent` | Optional `name`, `dist`, and `support`; exactly one root has `parent = -1`. |

All supported input TSV options may use `-` for standard input, subject to the single-standard-input rule.

Scalar contrast covariance sidecars accept either explicit covariance pairs
or sparse factor loadings. In a `covariance_representation=factor-loading`
row, `contrast_id_2` identifies a latent error column and
`sampling_covariance` contains a loading, not a covariance value. See the
[sampling-covariance specification](https://github.com/kfuku52/nwkit/blob/master/docs/guides/CLI_TSV_CONVENTIONS.md#sampling-covariance-representations)
for completeness and representation rules, including the distinction from
categorical cross-column audit tables.

## Output TSV vocabulary

- `branch_id` identifies nodes with 0-based level-order numbering. The root is `0`, and `parent = -1` means no parent.
- Qualified identifiers keep the same suffix, for example `target_branch_id` and `source_branch_id`.
- `node_class` values are `root`, `intnode`, and `leaf`.
- Columns containing comma-separated taxon labels end in `_taxa`, such as `descendant_taxa`, `target_taxa`, and `intruder_taxa`. Values are sorted for deterministic output; counts use `num_*_taxa`.
- Empty results still contain their documented header row. Missing output cells are empty.

## Compatibility names

These older interfaces remain accepted, but canonical output and new examples use the replacements below. Option aliases emit a deprecation warning; legacy ASR target values remain accepted as values and are normalized without an option-name warning.

| Older interface | Canonical interface |
| --- | --- |
| snake_case long options such as `--species_map_tsv` | kebab-case, for example `--species-map-tsv` |
| `dist -d RF` / `dist --dist RF` | `dist --metric rf` |
| `image --name-tsv` | `image --species-name-tsv` |
| `image --manifest` / `--attribution` | `--manifest-out` / `--attribution-out` |
| `sample --output-table` | `sample --report` |
| `skim --output-groupfile yes` | `skim --group-table-prefix PATH` |
| ASR `node_type` with value `tip` | `node_class` with value `leaf` |
| ASR `--target tip` / `missing_tip` values | `leaf` / `missing-leaf` |
| clade frequency `leaf_set`, `num_leaves` | `descendant_taxa`, `num_taxa` |
| monophyly `*_leaves`, `num_*_leaves` | `*_taxa`, `num_*_taxa` |
| transfer/compose `*_taxon_count` | `num_*_taxa` |
| report `node_id`, `target_node_id`, `source_node_id` | `branch_id`, `target_branch_id`, `source_branch_id` |

## Tree conversion

[`convert`](https://github.com/kfuku52/nwkit/wiki/nwkit-convert) uses `--from` and
`--to` for container formats. `--format` remains the ETE parser selector. Input
and output default to standard streams (`-`); named outputs use a transaction.
`--age-ci drop` explicitly removes intervals; other properties are not silently
discarded to produce plain Newick. `label --start` configures numbering, and
`validate --require-all-lengths yes` adds `missing_branch_length` to the existing
`issues` field without changing TSV columns.
