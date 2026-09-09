# RADTE workflow benchmark, protocol 1.0.0

This benchmark compares published dating workflows. The estimators, priors and
output bundles differ. A runtime ratio is **not** a claim of equivalent posterior
inference or equal statistical accuracy.

Measured source revisions:

- NWKIT 0.43.12: `db5b8a32c7608248db9f2b7b8aed16376779c5fb`.
- R RADTE 0.6.3: `b5594ce8da9e22834510a3b48b27251ccb2b488b`.
- PAML 4.10.10, banner dated 29 January 2026.

The measurement directory is separate from both development repositories. No
uncommitted implementation changes are included. `hardware.json` records the
host, executable architecture and numerical dependencies. Every backend used
x86_64 executables under Rosetta on an Apple M2 Max with 64 GiB RAM. Other desktop
workloads were active. These are observations on that shared host, not a release
regression test or a prediction of native arm64 performance.

## Two comparisons

1. **Branch input:** native RADTE and R RADTE chronos with requested models
   discrete, relaxed and correlated, each with `lambda=1`. All receive the same
   reconciled ML branch lengths and dated species tree. R uses
   `allow_constraint_drop=false`; its actual model and retry/fallback behavior
   are retained in the manifest.
   Without duplication or interval calibration, R directly transfers species
   ages; this fast path is recorded separately and is not counted as a fallback.
2. **Sequence input:** native auto inference, native auto inference plus Laplace
   intervals, and NWKIT's MCMCTree exact/approximate likelihood backends. All use
   the same alignment, topology and reconciliation. MCMCTree uses four serial
   chains, `nsample=20000`, `burnin=2000`, `sampfreq=10`, independent rates
   (`clock=2`) and the published prior defaults. Four chains override NWKIT's
   two-chain CLI default. Native uses JC69 with one gamma category; PAML uses
   JC69 with `alpha=0`. Native chronology bounds are hard; PAML's exported root
   and speciation calibrations are soft priors. Interior duplication constraints
   are not identical between these models.

R includes its PDF output bundle. MCMCTree includes posterior sampling, trace
validation and exported age/parameter samples. CLI wall time includes interpreter
startup, input reading and all outputs. Shared input preparation and simulation
are outside these times. The one-time unclocked branch optimization is recorded
separately as `prefit_seconds`; this is not the full upstream phylogenetic workflow.
The sequence comparison also starts from the supplied common ML gene tree.
Native's internal prefitting is initialized from lengths already optimized by
the same JC69 implementation. These are dating times given that tree, not
alignment-to-phylogeny-and-dates times; poor initial lengths can cost more.

## Inputs and scope

The simulator in the pinned NWKIT source generates independent JC69 alignments.
The primary scenario is a balanced species tree with root age 10 and a root
duplication at age 20. Branch rates are independent log-normal multipliers with
log SD 0.3 and baseline rate 0.01 per age unit. Species event ages are fixed, giving
an identifiable absolute time scale. The duplication ceiling is 100 age units.
These are arbitrary age units, not an empirical geological time scale.

Primary branch inputs are unclocked JC69 maximum-likelihood estimates from each
alignment, **not** the simulator's true branch lengths. Both root branches are
assigned half their identifiable combined length. The root split is not
identifiable under a reversible sequence model; the equal split is an explicit
convention shared by the branch-input methods. Known rooted topology and LCA
reconciliation are supplied, so this does not measure topology/reconciliation
estimation error. Original simulated branch lengths are preserved in `gene.nwk`
for an oracle reference and are not the primary dating input (`ml.nhx`).

- Main condition: 4 gene tips, 2,000 sites, 30 independent families, three timed
  repetitions per method and family, after one warmup per method on that condition.
- Exploratory scaling: 4/16/64/256 tips × 2,000/10,000 sites, three independent
  families per cell, one run per method and family.
- Sensitivity: internal duplication, loss, no duplication, a threefold rate shift
  in the second copy, and 20% internal species-age intervals with a fixed root
  anchor. These use eight species and three families each; actual gene-tip counts
  differ after loss or restriction to one copy. The no-duplication case checks a
  calibrated species root and is not an unconstrained duplication-age accuracy test.
- A separate check uses R RADTE's bundled 13-tip GeneRax example. Its true ages
  are unknown, so no simulation accuracy claim is made for it.
- Conditional profile/bootstrap/Laplace uncertainty methods are examined on a
  small pilot, with interval level 0.95 and 100 bootstrap replicates, using the
  published defaults and time limits retained in the run records.
- The primary scaling scenario has only **one free duplication age**, even at
  256 gene tips. A separate 64-tip, two-species condition has 61 free duplication
  ages and three independent families; it tests a different optimization dimension.
- Native sequence Laplace interval availability and coverage are assessed on
  200 independent four-tip, 2,000-site families (the 30 main families plus 170
  new families). Wilson 95% intervals quantify binomial uncertainty. Coverage
  among returned intervals and the fraction returning an interval containing
  truth are reported separately. This remains one JC69 simulation condition.
  Descriptive subsets by the actual auto-selected estimator are also retained;
  these are selected by the algorithm, not a randomized comparison of estimators.

The initial plan considered 30 families × three repetitions at every size.
Completed pilot jobs alone projected more than 12.8 hours before remaining cells
or warmups. The executed scope prioritizes a replicated main comparison and
three-family scaling. Ninety-second whole-workflow limits retain expensive,
failed and unfinished cases as such. R's internal 60-second per-attempt and
300-second total retry settings remain at their defaults; the outer benchmark
limit can stop the workflow earlier.

## Timing, memory and statistics

All jobs are serial; OMP, OpenBLAS, MKL, Accelerate and NumExpr thread limits are
one. Every measurement starts a fresh CLI process; filesystem/library caches
are warm after the explicit warmup. Job order is randomized within each family.
Repetitions reuse the same seeds and input files: they measure timing variation,
not additional independent biological samples or additional MCMC chains.

The first scaling family used a 25 ms polling timer and sampled process-tree RSS.
The main benchmark and subsequent families use blocking process completion for
wall time, `/usr/bin/time` for the largest-process peak RSS, and a 100 ms observer
for simultaneous process-tree RSS. Sampled peaks can miss short transients, and
RSS sums can count shared pages more than once. Capped runs may not have a kernel
RSS report; their observed sampled memory is retained. Timer and timeout checks
are saved in `selftest.json`.

For the main table, repetitions are first reduced to a median within each family.
Reported medians/IQRs and paired ratios then use families as independent units.
Paired-ratio confidence intervals resample families 4,000 times with a fixed seed.
Ratios use jointly completed runs and must be read with failure/timeout counts.
Scaling is exploratory, with three families, rather than a precise population
estimate. We do not claim small timing differences between R models exceed noise.

Rank-normalized split/folded R-hat, bulk ESS and tail ESS are computed independently
with ArviZ 0.23.4 on all retained MCMCTree trace parameters except chain/iteration
identifiers. The criterion is four chains, maximum R-hat < 1.01 and minimum bulk
and tail ESS >= 400. Constant, non-finite or undefined trace diagnostics do not
pass. Passing these checks is not proof that the full posterior was explored.
Native conditional intervals and R point estimates are not MCMC posterior draws.

A separate diagnostic grid starts fresh four-chain workflows with 1,000, 5,000,
then 20,000 retained draws per chain, keeping burn-in 2,000 and thinning 10.
Each candidate has its own 90-second limit. The grid stops at the first passing
candidate, workflow failure/timeout, or the largest budget. It covers the three
scaling families per size/site condition for both PAML likelihood modes.
Cumulative CLI time includes earlier candidates; diagnostic computation time is
reported separately. Cumulative grid time can exceed 90 seconds and is not
directly the same budget as one capped native run. No time to convergence is
extrapolated from a longer chain's runtime.
Grid diagnostics are freshly computed for every candidate; the later report
aggregation may cache identical trace diagnostics to avoid redundant analysis.
The grid records cumulative CLI time, diagnostic time, their sum, and the
observed driver wall time (which also includes launching the benchmark helper
and reading its result). These distinct totals avoid hiding experimental
driver overhead inside the dating algorithm time.

Accuracy summaries target the simulated duplication node `D`, not every repeated
speciation node. Shared-age equality, hard-bound compliance, interval availability,
width and observed coverage are recorded. Coverage from 30 or three families is
exploratory; this benchmark does not establish general 95% interval calibration.
R chronos does not enforce equal ages for separate gene nodes sharing an interval
species calibration. These differences are measured and reported in
`shared-age-checks.csv`, while native sharing guarantees are mandatory validation
checks. R's retained hard bounds and tree/table consistency are still checked.
R's no-drop policy retains its selected root/speciation calibrations; it does
not select all inferred interior duplication bounds. The per-run data therefore
also record unselected duplication-bound counts and violations of any original
event bounds. Hard bounds selected by R are checked using its documented
age-scaled numerical tolerance. The primary one-root-duplication condition has
no interior duplication bounds to omit.

## Reproduction

Use an isolated Python/R/PAML environment and install the versions recorded in
`hardware.json`. ArviZ is needed for reporting, not the timed NWKIT CLI. To reproduce
the original separation, install ArviZ into a separate environment used only for
`summarize.py` and report/diagnostic tools.

Place these scripts in a new directory alongside two source directories named
`nwkit/` and `RADTE/`, extracted from the exact revisions above. For example:

```sh
mkdir recorded reproduce
tar -xzf radte-benchmark-1.0.0.tar.gz -C recorded
cp recorded/*.py recorded/*.R reproduce/
cd reproduce
mkdir nwkit RADTE
git -C /path/to/nwkit-repository archive db5b8a32c7608248db9f2b7b8aed16376779c5fb | tar -x -C nwkit
git -C /path/to/RADTE-repository archive b5594ce8da9e22834510a3b48b27251ccb2b488b | tar -x -C RADTE
python -m venv --system-site-packages diagnostics-env
diagnostics-env/bin/python -m pip install arviz==0.23.4
python selftest.py
```

Keep the archive's `recorded/data` and `recorded/report` directories as the
reference observations. Do not copy their result JSON files into the fresh
reproduction directory: their command arrays contain the original absolute
paths, so the resume guard correctly rejects them under a different directory.
The scripts regenerate the shared inputs with the recorded seeds.

The raw `command` arrays and `pipeline.py` give the executed settings. Preserve
the original phase names and family seeds when resuming. A result is reused only
when its command and time cap match; use a new directory for changed settings.
The broad first pilot command was:

```sh
python legacy_timer.py --species 2 8 32 128 --sites 2000 10000 \
  --families 1 --phase pilot-v2 --cap 90
```

The original first-family command invoked the then-current `benchmark.py`.
`legacy_timer.py` reproduces its 25 ms polling timing/RSS protocol using the
current shared preparation and command builder; it is not a byte-for-byte
archive of the initial runner. Subsequent stages use the revised timer in
`benchmark.py`. The recorded historical measurements have not been rerun.

Then run `python pipeline.py` for the serial follow-on stages and
`python post_pipeline.py` after it finishes for the additional dimension,
coverage, diagnostic-grid, R profiling and analysis stages. The phases named
`pilot` and `pilot-valid` were setup smoke tests with R input-label/parser problems;
they are excluded from the published results. `pilot-v2` is the valid scaling
phase, despite its historical name. Instrumented `profile_native.py` and
`profile_R.R` runs are kept separate from the unmodified CLI timings.

After measurement, run `summarize.py` with the reporting environment, then
`validate_results.py`, `coverage_stats.py` and `plot_results.py`. The raw results,
input checksums and command arrays are the
source of the published tables. Large posterior traces can be regenerated from
the recorded seeds/settings; their hashes and independently calculated diagnostics
are retained even when they are not included in the small public data bundle.

`reuse_summary.py` inventories quadratic-summary availability across the 30 main
families and times the first three available summaries in family order, with
one warmup and three measured repeats. This eligibility rule was adopted after
the initial three families had no reusable summary; it does not select by
runtime or age accuracy. Reuse results are conditional on an available summary,
not representative of every auto-inference run. It supplies
`--likelihood-summary` instead of the alignment; the original
sequence likelihood cannot be revalidated from this summary alone. Summaries
that were unavailable are retained as unavailable, not silently replaced. Run
the reporting and validation scripts again after adding this study.

`bundle_results.py` packages reproduction scripts, shared inputs, commands,
result manifests, output summaries and the report CSV/JSON files, verifies every
included file against SHA-256, and writes an archive digest. The original
absolute paths in manifests describe the measured environment; recreate inputs
with these scripts under the new directory when reproducing runs. Full output
hash validation requires regenerated posterior traces and R PDF outputs, which
are omitted from the compact archive. Setup smoke tests are excluded.

The reproduction harness follows NWKIT's MIT license (`LICENSE-NWKIT.txt`).
The bundled GeneRax example comes from R RADTE at the revision above; its MIT
notice is preserved in `LICENSE-RADTE.txt`.

After `reuse_summary.py` completes, run `python finish_analysis.py` to rebuild and validate all final tables, figures and the Wiki draft, then `python bundle_results.py` to build and verify the compact archive.
