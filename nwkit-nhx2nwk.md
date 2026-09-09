# Legacy command: use `nwkit convert`

The NHX-to-Newick workflow of `nwkit nhx2nwk` has been integrated into
[`nwkit convert`](https://github.com/kfuku52/nwkit/wiki/nwkit-convert).
Use `nwkit convert` for new workflows. The legacy command remains available
for existing scripts; it has not been removed.

The migration options below are development-version additions; use a build
whose `nwkit convert --help` lists `--node-label` and `--properties`.

To copy the `S` property into internal node labels and explicitly remove NHX
properties:

```bash
nwkit convert \
  --infile input.nhx \
  --to newick \
  --node-label S \
  --properties drop \
  --outfile output.nwk
```

Example `input.nhx`:

```text
(A:1[&&NHX:S=Species_A:D=N],B:2[&&NHX:S=Species_B:D=N])n1:0[&&NHX:S=ancestor:D=N];
```

Example `output.nwk`:

```text
(A:1,B:2)'ancestor':0;
```

The NHX annotations are removed, and the root's `S` property becomes its
Newick node label. Leaf labels remain `A` and `B`.

Omit `--node-label S` if you only want to remove properties. Property removal
is explicit: the default `--properties keep` refuses lossy plain-Newick output.
`--properties drop` also removes normalized age/interval properties, but retains
ordinary comments and explicit rooting declarations. Missing properties leave
existing labels unchanged. Numeric property values become names; use `--format 1`
when reading those labels downstream.

`convert` validates input before writing output, preserves lexical branch-length
precision, and requires `--tree-index` for ambiguous multi-tree input. It is not
a byte-for-byte alias for the legacy writer. See the
[conversion guide](https://github.com/kfuku52/nwkit/wiki/nwkit-convert) for details.

In particular, `convert` rejects reserved NHX keys `name`, `dist`, and `support`
because they can override Newick fields. Move those values into Newick fields
or rename the properties before migrating such input.
