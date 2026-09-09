## Development checks

Use the repository's [development guide](https://github.com/kfuku52/nwkit/blob/master/DEVELOPMENT.md)
for environment setup, supported platforms, and benchmarks. The commands below
run from a source checkout with the development dependencies installed.

| Command | Purpose |
| --- | --- |
| `python tools/check.py quick` | Ruff lint/format, incremental type checks, and tests excluding the slow group |
| `python tools/check.py full` | All tests, coverage, dependency/security checks, uncached type checks, and complexity checks |
| `python tools/check.py dist` | Package contents, metadata, and reproducible wheel/source builds |
| `python tools/check.py release` | Full checks followed by distribution checks |

Focused checks are supported, for example:

```sh
python tools/check.py quick -- tests/test_draw.py
```

`full` and `release` always run the entire test suite. See the
[release checklist](https://github.com/kfuku52/nwkit/blob/master/RELEASING.md)
before a GitHub push.

## Formatting and complexity

Ruff formatting remains mandatory. Apply `python -m ruff format` to edited
files; CI checks formatting without rewriting source files.

Cyclomatic complexity is measured per function, method, and nested function.
It is a branching heuristic, not a proof of correctness or readability:

- Increases relative to `tools/complexity_baseline.json` produce review warnings.
- Both existing and new functions have a hard limit of 40.
- A documented exception can set a different hard limit. The legacy
  `draw_main` limit of 50 is retained explicitly.
- Average complexity is informational and does not determine success.

Split functions along useful responsibilities rather than merely reducing a
score. After reviewing a change and running its relevant tests, update the
comparison baseline when appropriate:

```sh
python tools/check_maintainability.py --update-baseline
```

This records reviewed increases and decreases only after hard limits pass;
it cannot bypass a limit. Exceptions in `tools/complexity_exceptions.json`
require an explicit limit, rationale, and existing test-file paths. Review
exception changes explicitly and run the referenced tests: the tool checks
their existence, not whether they provide sufficient coverage.
