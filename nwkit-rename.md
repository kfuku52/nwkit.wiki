## Overview

`nwkit rename` renames node labels either from an exact-match TSV mapping or with a regular expression.

The default target is leaf labels.

## Rename from a TSV mapping

### Command
```
nwkit rename -i tree.nwk -o renamed.nwk \
  --name-tsv names.tsv
```

The mapping table must contain `old_name` and `new_name` columns.

### Example input (`tree.nwk`)
```text
((A:1,B:1):1,(C:1,D:1):1);
```

### Example input (`names.tsv`)

| old_name | new_name |
| --- | --- |
| A | Alpha |
| C | Charlie |

### Example output (`renamed.nwk`)
```text
((Alpha:1,B:1):1,(Charlie:1,D:1):1);
```

## Rename internal nodes

### Command
```
nwkit rename -i tree.nwk -o renamed.nwk \
  --name-tsv names.tsv \
  --target intnode
```

## Regex-based renaming

### Command
```
nwkit rename -i tree.nwk -o renamed.nwk \
  --pattern '^sample_' \
  --replacement ''
```

## Other options

- `--require-all-old-names yes|no`: in TSV mode, require every `old_name` to match a target node
- `--require-match yes|no`: in regex mode, require at least one target name to match
- `--check-leaf-uniqueness yes|no`: fail if the renamed tree contains duplicated or empty leaf labels

The mapping table schema is summarized in [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions).

## References

- Huerta-Cepas, J.; Serra, F.; Bork, P. (2016). [ETE 3: Reconstruction, Analysis, and Visualization of Phylogenomic Data](https://doi.org/10.1093/molbev/msw046). *Molecular Biology and Evolution* 33:1635–1638. Software background for node-label manipulation. This paper describes ETE 3; NWKIT uses ETE 4. The command-specific rules above are NWKIT behavior.
