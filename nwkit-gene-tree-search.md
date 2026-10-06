## Overview

`nwkit gene-tree-search` detects structural anomaly candidates in a rooted gene
tree, proposes targeted moves of one or more tips, and optionally compares the
resulting complete-tip topologies with a freshly refitted baseline using
GeneRax EVAL. Available from default-branch version **0.43.40**; GeneRax is an
external executable required only for likelihood evaluation.

```mermaid
flowchart LR
  A[Rooted gene and species trees] --> B[Overlap covers and LCA cuts]
  B --> C[Joint regrafts retaining all tips]
  C --> D[Independent GeneRax EVAL fits]
  D --> E[Resolved joint improvement or baseline retained]
```

Structural detection is a hypothesis. Ancient duplications, differential loss,
ILS, species-tree error and sequence/model error can produce the same patterns.
The command does not diagnose contamination, long branch attraction or true
misplacement, delete sequences, or relabel paralogs as orthologs. A likelihood
gain is conditional on the model and evaluated candidates; it is not a P-value.

## Inputs and proposal-only use

Both trees must be rooted, strictly binary and have unique nonempty tip names.
The default species parser uses `GENUS_SPECIES[_...]`; a custom
`--species-regex`, `--species-parser taxonomic`, or `--species-map-tsv` with
`leaf_name` and `species_label` columns can supply species mappings. Every mapped
species must appear in the species tree. Explicit rooting declarations and
`--input-rooted` / `--species-tree-rooted` follow the
[shared conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions).

Create output directories first:

```sh
mkdir results
nwkit gene-tree-search -i gene.nwk --species-tree species.nwk \
  --species-parser taxonomic -o results/scores.tsv \
  --sets-out results/sets.tsv --candidates-out results/candidates.tsv \
  --report-out results/report.json --tree-out results/best.nwk
```

Without `--evaluation generax`, `best.nwk` retains the input topology. Smaller
D+L counts alone never trigger adoption. Output serialization removes internal
names, prior support and reconciliation annotations; recompute these after a
topology change. Only the primary score table accepts stdout (`-`). Gene/species
trees can use inline Newick or stdin, with only one stdin input per invocation.

## Detection and joint moves

For each species-overlap event, the detector chooses all copies of each shared
species on either child side and combines those choices into cover sets. LCA
duplication cuts, whole duplication child clades and pairwise unions of related
sets add proposals. Their sizes follow the detected patterns; a failed
singleton move does not prevent two-tip or larger proposals.

Maximal selected monophyletic components are detached together and regrafted
sequentially on a beam, retaining every tip at the final endpoint. Partial states
are ranked by rooted LCA D+L counts, without requiring single-move improvement.
Diagnostic pruning never changes the alignment used for likelihood comparison.
Loss counts exclude the ancestral stem above the gene root.

The topology induced by a detached component's original tips is preserved:
a monophyletic two-tip set moves as one clade. With multiple components, later
insertions may attach within earlier regrafts, so original components need not
remain monophyletic with respect to other inserted tips. Coupling uses pairwise unions of the best seed
sets, rather than every possible subset or recursive union. At least two tips
must remain in the backbone. Even large budgets do not remove these structural
restrictions.

| Option | Default | Budget |
|---|---:|---|
| `--max-moved-tips` | 8 | Tips in a detected set |
| `--max-proposals` | 64 | Ranked sets; also limits coupling seeds |
| `--max-set-states` | 20000 | Enumerated overlap-cover states |
| `--beam-width` | 16 | Partial regrafts per insertion |
| `--max-candidates` | 128 | Retained complete-tip topologies, including baseline |
| `--max-evaluations` | 64 | Evaluated topologies, including baseline |

Reports expose exclusions, beam discards and unevaluated candidates. Budgeted
retention prioritizes set representatives before filling by D+L rank; increasing
budgets and comparing results is needed to assess search sensitivity. The
proposal heuristic remains D+L even when likelihood fitting uses DTL.

## Joint likelihood evaluation

```sh
nwkit gene-tree-search -i gene.nwk --species-tree species.nwk \
  --species-parser taxonomic --evaluation generax \
  --alignment alignment.fa.gz --subst-model GTR+G4 --rec-model UndatedDL \
  --generax-command 'mpiexec -np 4 generax' \
  --workdir results/new-eval --eval-rounds 2 --root-policy optimize \
  -o results/scores.tsv --tree-out results/best.nwk \
  --sets-out results/sets.tsv --candidates-out results/candidates.tsv \
  --report-out results/report.json --audit results/audit.jsonl
```

The work directory must be new and independent of inputs and report paths.
Generated paths are relative to each round's recorded `cwd`, supporting spaces,
quotes and `#` in ancestor directories. Replay a recorded command from its `cwd`.
Every topology, including baseline, uses the same full-tip FASTA, substitution
model, species tree, reconciliation model, seed and number of rounds. FASTA
headers must be exact tip IDs without descriptions; compressed FASTA is accepted.
Use inline GeneRax substitution-model strings, such as `GTR+G4` or `LG+G4`.
Protein `N` is observed asparagine; an all-unknown sequence under a recognized
nucleotide model is rejected. Evaluation requires at least three tips.

`UndatedDL` (default) and `UndatedDTL` are supported. Each topology is an
independent artificial family with `--per-family-rates`; fitted reconciliation
rates are not shared across candidates. The objective is sequence log
likelihood plus reconciliation log likelihood, with explicit weight 1.
`--root-policy optimize` deduplicates unrooted-equivalent proposals and permits
GeneRax root optimization; `keep` retains rooted candidates and enforces each
root. This freshly fitted objective is different from an archived MAD-weighted
GeneRax run. See the [GeneRax documentation](https://github.com/BenoitMorel/GeneRax/wiki/GeneRax).

The default two rounds retain the best joint fit for each topology, including
baseline. Later rounds start from that best fit. Per-round scores, commands,
logs and chosen round are retained. These remain local parameter fits; unstable
rankings warrant more rounds and model/root sensitivity checks.

Reported score precision defines conservative rounding bounds. Only candidates
whose score intervals lie wholly above the baseline interval qualify; the
largest joint score among those candidates wins. Otherwise baseline is retained.
Statistical topology tests and LBA sensitivity analyses require separate methods.

Failure, timeout, nonfinite scores, invalid fitted branches or changed
topology/tips abort publication and preserve existing report outputs. Local
POSIX worker processes are killed with the launcher on failure, timeout or cancellation;
remote MPI jobs and non-POSIX worker cleanup depend on the launcher. The command
parses the launcher without a shell. Container-specific MPI configuration belongs
in the environment; it is not a portable command default.

## Outputs and evidence

| Output | Contents |
|---|---|
| `-o` / `--outfile` | Candidate IDs, JSON moved-tip arrays, tip/component counts, structural and fitted-root event counts, sequence/reconciliation/joint scores, rounding bounds, deltas and selection |
| `--sets-out` | Detected sets, sources, stable constraint IDs and diagnostic pruning gains |
| `--candidates-out` | Candidate IDs and complete-tip proposed Newick |
| `--tree-out` | Selected fitted tree, or input topology without evaluation |
| `--report-out` | Input hashes, budgets, coverage, per-round fits and selection metadata |
| `--audit` | Shared JSON Lines audit including companion outputs and stdin hashes |

`fitted_*` event counts describe the optimized output root; unprefixed counts
describe each proposed root. They are LCA/SO structural counts, not maximum
likelihood DTL event assignments. Missing likelihood fields mean that a retained
candidate was not evaluated. All companion outputs are staged together and
protected against input/audit collisions.

The supplied BMI1 fixture has 79 genes, 27 species and 3,273 nucleotide sites.
The detector ranks `Nymphaea_colorata_GeneID116261861` first without a gene-ID
rule; renaming tips preserves the detection. This is real input with unknown
biological truth. A prior full-attachment comparison did not support moving
that tip into an angiosperm-only sister subtree under its tested joint model.
It establishes neither contamination nor the absence of LBA.

For all attachment positions of the automatically top-ranked BMI1 set, use
`--max-proposals 1 --beam-width 256 --max-candidates 256 --max-evaluations 256`.
This is exhaustive only for that component on its fixed backbone, leaving other
sets and rearrangements outside the comparison.

- [Command guide](https://github.com/kfuku52/nwkit/blob/master/docs/guides/GENE_TREE_SEARCH.md)
- [BMI1 protocol, provenance and historical results](https://github.com/kfuku52/nwkit/blob/master/docs/validation/GENE_TREE_SEARCH_BMI1.md)
- [Committed fixture](https://github.com/kfuku52/nwkit/tree/master/tests/data/gene_tree_search/bmi1)
- [Reference, failure and real-backend tests](https://github.com/kfuku52/nwkit/blob/master/tests/test_gene_tree_search.py)
