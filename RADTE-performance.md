# RADTE workflow performance

Benchmark artifact **1.0.0**, measured 9 September 2026. This page compares
published NWKIT **0.43.12** (`db5b8a3`) and R RADTE **0.6.3** (`b5594ce`), using
PAML **4.10.10** where applicable. Later development changes are outside scope.

The workflows use different estimators, priors and uncertainty outputs.
Time ratios describe the complete commands below, not equivalent posterior
inference or a general claim of equal accuracy.

The main four-tip, 2,000-site condition gives median CLI times of **1.29 s**
for native branch and **5.01 s** for R discrete; native sequence takes **3.13 s**,
versus **6.45 s** for approximate and **40.19 s** for exact MCMCTree at the fixed
20,000-draw budget. However, approximate MCMCTree passed the separate diagnostic
grid in **1.82–2.87 s for its final candidate** on three families (including
failed earlier candidates: **1.82–4.63 s**). Native is therefore not uniformly
faster across stopping rules. Native nominal 95% Laplace intervals cover the
true age in only **81.6% of available intervals** in the 200-family extension.

## Main comparison: 30 independent families

Four gene tips, 2,000 JC69 sites, known rooted topology and reconciliation,
one root duplication with true age 20, fixed species-root age 10, duplication
ceiling 100. Each method has one warmup and three measured repetitions per
family. Repetitions are reduced to a family median before the reported
between-family summaries. Times include interpreter startup and all CLI outputs.

Branch-input methods receive the same unclocked ML branch estimates from the
alignment. Sequence-input methods receive the same alignment. Input preparation
is excluded from the dating CLI time and recorded separately. R includes its
PDF output bundle. PAML includes four serial chains and posterior output.
The sequence comparison also supplies the common ML gene tree. Native's
internal prefit starts from lengths already optimized by the same JC69 code;
these times do not include inferring a gene phylogeny from raw sequences.

![Main workflow times](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/radte-20260909/main-runtime.png)

| Workflow | Completed / attempts | Median s | IQR s | Sampled tree RSS MiB |
| --- | --- | --- | --- | --- |
| Native branch | 90/90 | 1.29 | 1.24–1.52 | 133 |
| R discrete | 90/90 | 5.01 | 4.93–5.82 | 161 |
| R relaxed | 90/90 | 5.83 | 5.01–6.98 | 153 |
| R correlated | 90/90 | 4.97 | 4.90–5.34 | 149 |
| Native sequence | 90/90 | 3.13 | 3.05–3.25 | 149 |
| Native sequence + Laplace | 90/90 | 3.11 | 3.05–3.23 | 149 |
| MCMCTree exact | 90/90 | 40.19 | 37.72–41.89 | 310 |
| MCMCTree approximate | 90/90 | 6.45 | 6.34–6.65 | 312 |

RSS is the sampled simultaneous sum over the CLI process tree, not unique
physical memory; shared pages can be counted more than once. The raw data also
retain the kernel peak for the largest individual process. All main attempts
have a 90-second whole-workflow cap.

| Paired time ratio | Median | 95% family-bootstrap interval | Families |
| --- | --- | --- | --- |
| R discrete / Native branch | 3.92× | 3.82–3.98× | 30 |
| R relaxed / Native branch | 4.03× | 3.91–5.22× | 30 |
| R correlated / Native branch | 3.89× | 3.80–3.96× | 30 |
| MCMCTree exact / Native sequence | 12.67× | 12.22–12.92× | 30 |
| MCMCTree approximate / Native sequence | 2.06× | 2.04–2.08× | 30 |

![Paired workflow time ratios](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/radte-20260909/paired-ratios.png)

Intervals resample independent families 4,000 times. Ratios use jointly
completed runs. Do not interpret three repetitions as three biological samples.

## Accuracy, fallback and interval availability

The target is the simulated duplication age, in arbitrary age units.
Fallback counts include native auto switching to empirical-Bayes joint MAP and
R changing its requested model or smoothing value. An unavailable interval is
retained as unavailable even when the point estimate completes.

| Workflow | Age bias | Age RMSE | Fallback runs / 90 | Intervals returned / 90 |
| --- | --- | --- | --- | --- |
| Native branch | 0.36 | 3.24 | 0 | 0 |
| R discrete | 0.03 | 3.18 | 0 | 0 |
| R relaxed | 72.57 | 75.93 | 9 | 0 |
| R correlated | 41.38 | 48.23 | 0 | 0 |
| Native sequence | 0.27 | 3.22 | 78 | 0 |
| Native sequence + Laplace | 0.27 | 3.22 | 78 | 87 |
| MCMCTree exact | 1.45 | 3.73 | 0 | 90 |
| MCMCTree approximate | 1.45 | 3.73 | 0 | 90 |

<details>
<summary>Actual estimators used (first repeat, 30 independent families)</summary>

| Requested workflow | Actual estimator | R lambda | Families |
| --- | --- | --- | --- |
| R correlated | correlated | 1.00 | 30 |
| R discrete | discrete | 1.00 | 30 |
| R relaxed | discrete | 1.00 | 3 |
| R relaxed | relaxed | 1.00 | 27 |
| Native branch | marginal-lognormal | — | 30 |
| MCMCTree exact | mcmctree-posterior-mean | — | 30 |
| MCMCTree approximate | mcmctree-posterior-mean | — | 30 |
| Native sequence | sequence-empirical-bayes-map | — | 26 |
| Native sequence | sequence-marginal-quadratic | — | 4 |
| Native sequence + Laplace | sequence-empirical-bayes-map | — | 26 |
| Native sequence + Laplace | sequence-marginal-quadratic | — | 4 |

</details>

![Memory and simulated age accuracy](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/radte-20260909/memory-and-accuracy.png)

Native uses hard chronology bounds. MCMCTree uses soft calibration priors and
different rate/time priors; its full posterior is not the native conditional
interval calculation. R uses `allow_constraint_drop=false`, requested
`lambda=1`, and each of its three chronos models.
For interval species calibrations, R retains the bounds but does not force
separate gene nodes representing one species event to have identical ages.
These are different constraints, and the observed spreads are retained in
[the shared-age checks](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-20260909/shared-age-checks.csv).
R's no-drop option retains selected root/speciation calibrations; inferred
interior duplication bounds are not all selected. Their counts and any original
event-bound violations are retained in the per-run data. The primary root-only
duplication condition has no such interior bounds to omit.

The native sequence + Laplace coverage extension has **200**
independent families: **200** workflows completed,
**190** returned intervals, and
**155** intervals contained the true age.
Coverage among available intervals is **155/190 = 81.6%** (Wilson 95% interval
75.5–86.4%), substantially below the nominal 95%. A correct interval was returned
for **155/200 = 77.5%** of all families; 10 families returned no interval.
Median interval width is 9.29 age units; point-estimate bias is 0.76 and RMSE 3.31.

| Actual auto-selected estimator | Families | Intervals available | Truth covered / available | Coverage (Wilson 95% interval) |
| --- | --- | --- | --- | --- |
| Empirical-Bayes joint MAP | 171 | 171 | 150/171 | 87.7% (82.0–91.8%) |
| Marginal quadratic | 29 | 19 | 5/19 | 26.3% (11.8–48.8%) |

These are algorithm-selected subsets, not randomized estimator comparisons.
The conditional intervals show undercoverage in this small JC69 condition;
the experiment does not establish general calibration or a causal advantage
of one auto-selected estimator. See [full coverage results](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-20260909/coverage-200.json).

The following interval summaries use only the first timing repetition per
independent family. The three-family uncertainty study is descriptive; its small
sample cannot establish coverage calibration. Widths are in the same age units.

| Study | Workflow | Families | Intervals returned | Truth covered | Median interval width |
| --- | --- | --- | --- | --- | --- |
| main-small | MCMCTree exact | 30 | 30 | 28 | 12.03 |
| main-small | MCMCTree approximate | 30 | 30 | 28 | 11.95 |
| main-small | Native sequence + Laplace | 30 | 29 | 23 | 7.81 |
| uncertainty | branch-bootstrap | 3 | 3 | 2 | 6.12 |
| uncertainty | branch-laplace | 3 | 3 | 2 | 6.97 |
| uncertainty | branch-profile | 3 | 3 | 2 | 8.60 |
| uncertainty | sequence-bootstrap | 3 | 3 | 0 | 3.49 |
| uncertainty | sequence-profile | 3 | 3 | 2 | 9.29 |

## MCMCTree diagnostics and measured diagnostic grid

The fixed-budget main comparison retains 20,000 draws per chain after 2,000
burn-in iterations, thinning 10, four independent chains. ArviZ 0.23.4 evaluates
all trace parameters except chain/iteration identifiers. A pass requires
rank-normalized split/folded R-hat < 1.01 and both bulk/tail ESS ≥ 400 for all
parameters. Constant, non-finite and undefined diagnostics do not pass.
The table uses the first timing repeat from each family; repeated identical
traces do not constitute more independent chains.

| Workflow | Diagnostic pass / families | Median max R-hat | Median min bulk ESS | Median min tail ESS | Median min bulk ESS/s |
| --- | --- | --- | --- | --- | --- |
| MCMCTree exact | 30/30 | 1.000 | 8378 | 9601 | 204.42 |
| MCMCTree approximate | 30/30 | 1.000 | 8544 | 10014 | 1196.55 |

The separate diagnostic grid starts fresh four-chain commands at 1,000, 5,000,
then 20,000 retained draws per chain and stops on a pass, workflow failure or
timeout, or exhaustion of the grid. Each candidate has its own 90-second cap;
cumulative CLI time includes earlier candidates and can exceed 90 seconds.
Diagnostic computation time is separate. Values below are conditional on a
pass; all unsuccessful attempts remain in the raw data. No runtime is linearly
extrapolated to predict convergence. A diagnostic pass is not proof of full
posterior exploration.

| Tips | Sites | Workflow | Pass / families | Median cumulative CLI s, passes | Median diagnostics s, passes | Passing retained draws/chain |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | 2000 | MCMCTree exact | 3/3 | 14.66 | 0.11 | 1000; 5000 |
| 4 | 2000 | MCMCTree approximate | 3/3 | 4.59 | 0.11 | 1000; 5000 |
| 4 | 10000 | MCMCTree exact | 3/3 | 21.11 | 0.12 | 5000; 20000 |
| 4 | 10000 | MCMCTree approximate | 3/3 | 11.04 | 0.41 | 5000; 20000 |
| 16 | 2000 | MCMCTree exact | 0/3 | — | — |  |
| 16 | 2000 | MCMCTree approximate | 3/3 | 4.41 | 0.07 | 1000 |
| 16 | 10000 | MCMCTree exact | 0/3 | — | — |  |
| 16 | 10000 | MCMCTree approximate | 3/3 | 64.54 | 0.91 | 5000; 20000 |
| 64 | 2000 | MCMCTree exact | 0/3 | — | — |  |
| 64 | 2000 | MCMCTree approximate | 1/3 | 82.80 | 0.19 | 1000 |
| 64 | 10000 | MCMCTree exact | 0/3 | — | — |  |
| 64 | 10000 | MCMCTree approximate | 0/3 | — | — |  |
| 256 | 2000 | MCMCTree exact | 0/3 | — | — |  |
| 256 | 2000 | MCMCTree approximate | 0/3 | — | — |  |
| 256 | 10000 | MCMCTree exact | 0/3 | — | — |  |
| 256 | 10000 | MCMCTree approximate | 0/3 | — | — |  |

For the matched first three four-tip/2,000-site families, approximate MCMCTree's
passing candidates took 2.87, 2.79 and 1.82 s (5,000, 5,000 and 1,000 retained
draws/chain). Including unsuccessful earlier candidates gives 4.63, 4.59 and
1.82 s of CLI time, plus 0.11, 0.12 and 0.03 s for diagnostics. Entire grid-driver
wall times were 7.12, 7.10 and 2.97 s, including orchestration/startup overhead.
This small subset should not be treated as a 30-family timing estimate.
Across all 48 grid case/method combinations, 19 passed within the tested budgets.

## Exploratory scaling

Three independent families per size/site cell, one attempt per method and
family. Lines show completed-run medians; triangles mark 90-second timeouts.
This is exploratory scaling, not a precise 30-family estimate at every size.
The primary trees have **one free duplication age even at 256 tips**.

![Exploratory runtime scaling](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/radte-20260909/scaling-runtime.png)

Completed attempts / all attempts:

| Tips | Sites | Native branch | R discrete | R relaxed | R correlated |
| --- | --- | --- | --- | --- | --- |
| 4 | 2000 | 3/3 | 3/3 | 3/3 | 3/3 |
| 4 | 10000 | 3/3 | 3/3 | 3/3 | 3/3 |
| 16 | 2000 | 3/3 | 3/3 | 3/3 | 3/3 |
| 16 | 10000 | 3/3 | 3/3 | 3/3 | 3/3 |
| 64 | 2000 | 3/3 | 3/3 | 3/3 | 3/3 |
| 64 | 10000 | 3/3 | 3/3 | 3/3 | 3/3 |
| 256 | 2000 | 3/3 | 3/3 | 3/3 | 3/3 |
| 256 | 10000 | 3/3 | 3/3 | 3/3 | 3/3 |

| Tips | Sites | Native sequence | Native sequence + Laplace | MCMCTree exact | MCMCTree approximate |
| --- | --- | --- | --- | --- | --- |
| 4 | 2000 | 3/3 | 3/3 | 3/3 | 3/3 |
| 4 | 10000 | 3/3 | 3/3 | 3/3 | 3/3 |
| 16 | 2000 | 3/3 | 3/3 | 0/3 | 3/3 |
| 16 | 10000 | 3/3 | 3/3 | 0/3 | 3/3 |
| 64 | 2000 | 3/3 | 3/3 | 0/3 | 0/3 |
| 64 | 10000 | 3/3 | 1/3 | 0/3 | 0/3 |
| 256 | 2000 | 0/3 | 0/3 | 0/3 | 0/3 |
| 256 | 10000 | 0/3 | 0/3 | 0/3 | 0/3 |

## Boundary conditions and uncertainty costs

Sensitivity cases test internal duplication, loss, no duplication, a threefold
rate shift and interval calibration. A separate 64-tip tree has 61 free
duplication ages. Conditional uncertainty options use the published defaults
with interval level 0.95, 100 bootstrap replicates and the same 90-second outer
cap. R's bundled 13-tip GeneRax example has unknown
true ages, so its results describe runtime and compatibility, not accuracy.

<details>
<summary>All supplementary conditions and uncertainty methods</summary>

| Study | Scenario | Tips | Workflow | Completed / attempts | Median s | Age RMSE | Fallback runs |
| --- | --- | --- | --- | --- | --- | --- | --- |
| cached-summary | root | 4 | Native sequence + Laplace | 9/9 | 2.93 | 3.59 | 0 |
| many-duplications | many-duplications | 64 | R discrete | 3/3 | 12.26 | 4.51 | 0 |
| many-duplications | many-duplications | 64 | Native branch | 3/3 | 1.62 | 4.98 | 0 |
| many-duplications | many-duplications | 64 | MCMCTree approximate | 0/3 | — | — | — |
| many-duplications | many-duplications | 64 | Native sequence | 3/3 | 43.77 | 4.74 | 3 |
| real-example | bundled-GeneRax | 13 | R correlated | 3/3 | 11.27 | — | 3 |
| real-example | bundled-GeneRax | 13 | R discrete | 3/3 | 5.41 | — | 0 |
| real-example | bundled-GeneRax | 13 | R relaxed | 3/3 | 11.28 | — | 3 |
| real-example | bundled-GeneRax | 13 | Native branch | 3/3 | 1.19 | — | 0 |
| sensitivity | intervals | 16 | R discrete | 3/3 | 5.53 | 4.05 | 0 |
| sensitivity | intervals | 16 | Native branch | 3/3 | 1.25 | 4.36 | 0 |
| sensitivity | intervals | 16 | MCMCTree approximate | 3/3 | 48.99 | 4.47 | 0 |
| sensitivity | intervals | 16 | Native sequence | 3/3 | 4.80 | 4.17 | 3 |
| sensitivity | intervals | 16 | Native sequence + Laplace | 3/3 | 5.03 | 4.17 | 3 |
| sensitivity | loss | 12 | R discrete | 3/3 | 5.02 | 4.89 | 0 |
| sensitivity | loss | 12 | Native branch | 3/3 | 1.23 | 5.29 | 0 |
| sensitivity | loss | 12 | MCMCTree approximate | 3/3 | 30.28 | 5.95 | 0 |
| sensitivity | loss | 12 | Native sequence | 3/3 | 3.63 | 5.13 | 3 |
| sensitivity | loss | 12 | Native sequence + Laplace | 3/3 | 3.78 | 5.13 | 3 |
| sensitivity | nested | 12 | R discrete | 3/3 | 4.89 | 0.85 | 0 |
| sensitivity | nested | 12 | Native branch | 3/3 | 1.20 | 0.68 | 0 |
| sensitivity | nested | 12 | MCMCTree approximate | 3/3 | 30.02 | 0.84 | 0 |
| sensitivity | nested | 12 | Native sequence | 3/3 | 3.50 | 0.87 | 3 |
| sensitivity | nested | 12 | Native sequence + Laplace | 3/3 | 3.56 | 0.87 | 3 |
| sensitivity | no-dup | 8 | R discrete | 3/3 | 2.76 | 0.00 | 0 |
| sensitivity | no-dup | 8 | Native branch | 3/3 | 1.19 | 0.00 | 0 |
| sensitivity | no-dup | 8 | MCMCTree approximate | 3/3 | 18.10 | 0.00 | 0 |
| sensitivity | no-dup | 8 | Native sequence | 3/3 | 3.10 | 0.00 | 3 |
| sensitivity | no-dup | 8 | Native sequence + Laplace | 3/3 | 3.11 | 0.00 | 3 |
| sensitivity | rate-shift | 16 | R discrete | 3/3 | 5.17 | 3.02 | 0 |
| sensitivity | rate-shift | 16 | Native branch | 3/3 | 1.22 | 5.08 | 0 |
| sensitivity | rate-shift | 16 | MCMCTree approximate | 3/3 | 47.84 | 9.48 | 0 |
| sensitivity | rate-shift | 16 | Native sequence | 3/3 | 5.07 | 4.93 | 3 |
| sensitivity | rate-shift | 16 | Native sequence + Laplace | 3/3 | 5.32 | 4.93 | 3 |
| uncertainty | root | 4 | branch-bootstrap | 3/3 | 2.30 | 6.47 | 0 |
| uncertainty | root | 4 | branch-laplace | 3/3 | 1.16 | 6.47 | 0 |
| uncertainty | root | 4 | branch-profile | 3/3 | 1.17 | 6.47 | 0 |
| uncertainty | root | 4 | sequence-bootstrap | 3/3 | 10.72 | 6.31 | 3 |
| uncertainty | root | 4 | sequence-profile | 3/3 | 3.57 | 6.31 | 3 |

</details>

## Summary reuse and phase profiles

Only 4/30 main native sequence families produced a reusable quadratic summary.
The first three available families were timed, with identical estimator, point
age and interval endpoints in each comparison.

| Family | Original median s | Cached median s | Original / cached |
| --- | --- | --- | --- |
| f004 | 3.03 | 2.93 | 1.03× |
| f011 | 3.46 | 2.99 | 1.16× |
| f014 | 2.97 | 2.92 | 1.02× |

This small eligible subset shows no large general
saving; startup and other work remain. See [reuse comparisons](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-20260909/summary-reuse-comparison.json)
and the protocol's eligibility rule.

Separate instrumented profiles identify costs but are not substituted for the
primary CLI measurements. Selected native phases can overlap and must not be summed.

| Profile | Selected observed phase costs |
| --- | --- |
| Native sequence + Laplace, 4 tips/2,000 sites | 2.90 s total; imports 1.03 s; prefit 1.70 s; Laplace 0.008 s |
| Approximate MCMCTree, 16 tips/2,000 sites | 46.64 s total; four serial sampling calls 39.15 s combined; approximate preparation 0.086 s; result tables 1.84 s |
| R discrete, 4 tips | Dating 2.21 s; tree reads 0.62 s; output writing 0.80 s; PDFs 0.061 s |
| R discrete, 64 tips | Dating 2.66 s; tree reads 0.54 s; output writing 0.77 s; PDFs 0.074 s |

R profile times begin inside the instrumented script. PDF generation is a small
part of these profiles and does not explain the full R/native runtime gap.

## Reproduction and limits

These observations are from a shared Apple M2 Max desktop, 64 GiB RAM, with
x86_64 Python/R/PAML executables under Rosetta. Other desktop work was active.
Jobs are serial with numerical-library thread counts set to one. This does
not predict native arm64 performance or replace a controlled regression test.

Primary branch lengths are ML estimates, not true simulated lengths. Under a
reversible sequence model the two root lengths are identifiable only by their
sum; their equal split is an explicit convention shared by branch-input methods.
The experiment assumes correct topology/reconciliation and fixed species-event
ages except the stated interval sensitivity. It does not cover HKY/GTR,
proteins, codons or inferred reconciliation uncertainty.

The initial all-cell plan projected over 12.8 hours from completed pilot jobs
alone. The executed allocation is a 30-family replicated small condition,
three-family scaling and bounded sensitivity/coverage/diagnostic studies.
The first scaling family used 25 ms RSS polling; subsequent families and the
main comparison use blocking completion timing, kernel largest-process RSS and
100 ms process-tree sampling. The timer and timeout behavior were self-tested.

Validation checked 1215 completed workflows,
10882 distinct input/output file hashes,
shared ages, retained hard bounds, ultrametric output and node/table agreement.
There were 1 repeated case/method
groups whose target estimates differed by at least 1e-6; see
[repeat equivalence](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-20260909/repeat-equivalence.csv). The one differing group was
approximate MCMCTree on `root-t4-s2000-f003`, with a 0.02045-age-unit spread
across timing repetitions despite the same nominal seed. Its cause was not
isolated; these results are retained, and byte-identical regeneration is not
claimed for that backend workflow.
There were 15 completed runs with
shared-age spreads above 1e-7; R interval-calibration differences are recorded
as scientific results, while native sharing violations fail validation.

- [Protocol and complete reproduction instructions](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-20260909/README.md)
- [Reproduction scripts, inputs and compact raw outputs](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-20260909/radte-benchmark-1.0.0.tar.gz)
- [Archive SHA-256 and file count](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-20260909/bundle-manifest.json)
- [Per-run CSV](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-20260909/runs.csv), [condition summaries](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-20260909/summary.csv), [paired ratios](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-20260909/paired-ratios.csv)
- [Diagnostic grid](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-20260909/convergence-grid.json), [200-family coverage](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-20260909/coverage-200.json)
- [Validation](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-20260909/validation.json), [hardware](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/assets/radte-20260909/hardware.json)
- [Pinned NWKIT source](https://github.com/kfuku52/nwkit/tree/db5b8a32c7608248db9f2b7b8aed16376779c5fb)
- [Pinned R RADTE source](https://github.com/kfuku52/RADTE/tree/b5594ce8da9e22834510a3b48b27251ccb2b488b)

Large posterior traces, backend temporary files and R PDF bundles are omitted
from the compact archive; their output hashes and trace diagnostics are kept,
and the recorded seeds/settings allow regeneration.
