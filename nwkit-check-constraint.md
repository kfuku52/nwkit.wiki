# Verify a partial topological constraint

After inference, check that the tree retains every alignment tip and displays
the required unrooted splits. Supply one alignment ID per line, including
taxa left free by the constraint.

```sh
nwkit check-constraint --infile ml.treefile --constraint constraint.nwk \
  --species-list alignment-tips.txt --outfile constraint-check.json
```

Free tips can attach anywhere. The JSON reports discrepancies and the command
exits nonzero on a mismatch. Each violated interval identifies one side of a
missing split as an inclusive, zero-based slice of `constraint_tip_order`.
A star constraint has zero required splits.

[Create a constraint](https://github.com/kfuku52/nwkit/wiki/nwkit-constrain) ·
[Audit and verify a partial constraint](https://github.com/kfuku52/nwkit/blob/master/docs/guides/PARTIAL_CONSTRAINTS.md)
