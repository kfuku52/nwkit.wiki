## Overview

Every NWKIT subcommand accepts `--audit PATH`. When supplied, the command appends one JSON object to a JSON Lines file after execution. Reusing the same path across a pipeline creates an ordered, machine-readable execution history without changing the primary tree or table stream.

## Examples

### Command

```
nwkit sanitize --audit pipeline.audit.jsonl < raw.nwk |
nwkit rename --name-tsv names.tsv --audit pipeline.audit.jsonl |
nwkit rescale --factor 0.001 --audit pipeline.audit.jsonl \
  --outfile final.nwk
```

### Input

#### raw.nwk

```
((A:1000,B:2000):3000,C:4000);
```

#### names.tsv

```tsv
old_name	new_name
A	Alpha
B	Beta
```

### Output

#### final.nwk

```
((Alpha:1,Beta:2):3,C:4);
```

#### pipeline.audit.jsonl

The audit contains three complete JSON objects. Selecting only the command, version, and status fields gives:

```json
{"command":"sanitize","nwkit_version":"0.36.0","status":"ok"}
{"command":"rename","nwkit_version":"0.36.0","status":"ok"}
{"command":"rescale","nwkit_version":"0.36.0","status":"ok"}
```

`--audit` requires a file path; `--audit -` is rejected because standard output is reserved for the command's primary result. Missing parent directories are created, and existing audit files are appended rather than overwritten.

## Record contents

The current schema is `nwkit-audit-v1`. Each record contains:

- UTC start time, duration, NWKIT version, command, argument vector, and parsed arguments;
- execution `status` and structured error information;
- random-seed arguments;
- external-resource settings such as download directory, taxonomy source, rank, and species parser;
- input file paths, byte counts, and SHA-256 hashes;
- a primary-input summary including Newick format interpretation, ambiguity, tree count, first-tree tip count, and structural rootedness when available;
- standard-input byte count, SHA-256 hash, and owning input argument when any supported input is piped;
- output file or directory paths, sizes, file counts where applicable, and SHA-256 hashes;
- standard-output byte count and SHA-256 hash;
- warnings and up to 500 standard-error message lines.

An audit record is also attempted when a command fails after argument parsing
has succeeded and execution has entered the audit context. This makes a failed
input validation, strict transfer, or external-resource lookup visible in the
same history as successful steps. Parser errors, such as an unknown option or
a missing required option, happen before that context and do not create an
audit record. For example, `nwkit asr --audit parse-error.jsonl` lacks the
required trait options and exits without creating the audit file. An invalid
audit destination such as `--audit -` is also rejected before execution.

Planned output paths are captured before execution and remain in a failed
record even when the command stops before creating those outputs. This keeps
the intended destination auditable alongside the error.

## Audits and operation-specific reports

The JSONL audit records execution provenance. Operation-specific TSV reports record biological or structural decisions. For example:

- `transfer --report` and `compose --report` describe exact, projected, ambiguous, transferred, and rejected values;
- `diff --outfile` describes tree differences;
- `annotate --report` describes table joins and aggregations;
- `validate --outfile` describes input conditions and issues.

For a reconstructable workflow, retain both layers with the output: the audit answers “what command ran on which bytes?”, while the report answers “why was this clade or value accepted, skipped, or rejected?”

See [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions) for the single-standard-input rule and shared report vocabulary.

## Sharing considerations

Audit records include command arguments and resolved local paths. Review them before public deposition if paths, labels, or arguments contain sensitive information. Input files are represented by summaries and hashes rather than copied, but inline input supplied directly as an argument remains visible in `argv` and `arguments`.
