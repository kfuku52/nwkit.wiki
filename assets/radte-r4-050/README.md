# Native RADTE model comparison on 32-tip trees

Study archive 1.0.0 for [nwkit radte](https://github.com/kfuku52/nwkit/wiki/nwkit-radte).
The experiment evaluates **duplication age point estimates** on simulated data.
Speciation ages and topology are known. The experiment does not evaluate
tree reconstruction, alignment error, or uncertainty coverage.

## Reproduce the figures and estimates

Use a fresh directory after extracting the archive. With NumPy and Matplotlib
installed, run the following to regenerate the tables and figures from the
recorded per-family results. The output directory must be new.

```sh
bash reproduce.sh
```

To simulate and fit the trees again, install [NWKIT 0.50.0](https://github.com/kfuku52/nwkit/tree/2d4e02f1bd60ef23d7cbcef361caff1d7cd650e5)
with both compiled extensions. Use the following command from the study directory.

```sh
OUT=repeat JOBS=4 bash reproduce.sh simulate
```

Set `TIME_CLI=1` to add a separate CLI timing run after simulation on macOS.
This uses `/usr/bin/time -l` to collect process peak RSS. In both modes the
script sets BLAS and OpenMP to one thread. Avoid disabling Python assertions.
Different numerical libraries or processors can change optimizer trajectories.

## Files

- `example/` contains the seven input files for the Wiki commands. They come
  from replicate 0 in the low-change GY condition (family `GY-0-0000`).
- `experiment.py` generates inputs and invokes NWKIT's RADTE parser and handler.
  Family IDs use the generating model, rate index (0 or 1) and zero-based replicate.
- `verify.py` validates the full rerun. It reconstructs the standard translation
  table independently, matches duplications by descendant tips and checks
  branch bounds, input hashes and output records.
- `analysis.py` computes point errors and paired family-bootstrap intervals.
  `crosscheck.py` independently verifies the tables against the exported ages
  and computes worst-case sample bounds for missing estimates.
  `plot.py` renders the figures. `timing.py` measures three models on the
  example family in new CLI processes and compares the results with the fits
  used in the accuracy analysis.
- `results/raw.jsonl` contains seeds, true ages, simulated branch lengths,
  alignment hashes, estimates, diagnostic flags and errors. The generator
  recreates all alignments and input trees. Gene branch lengths in this file
  are in substitutions per nucleotide for GTR and nucleotide changes per
  codon for GY and ECMK07.
- `results/events.csv` lists all duplication ages. Only rows marked
  `complete=1` enter the paired analysis. `results/diagnostics.csv` reports
  counts for each model and generating condition. A boundary count in the
  prefit concerns a substitution parameter or branch length.
- `results/summary.csv` reports age errors by model and branch type.
  `within_one_unit_of_bound` is the fraction of estimates within one time
  unit of either age bound. All such estimates enter the error statistics.
  `best_family_fraction` includes ties. Bias is the estimate minus truth.
- `results/paired.csv` reports MAE differences as minuend minus subtrahend.
  Positive values favor the subtrahend. `lo95` and `hi95` are pointwise
  95% intervals. `lo_bonferroni_3` and `hi_bonferroni_3` adjust for the
  three model contrasts within each row group, without adjusting across
  generating conditions or branch subsets.
- `results/timing.csv` contains the warmup (run 0) and three timed runs per
  model. The time includes CLI startup, prefit, reconciliation, optimization
  and output writing. The first fit of each model is excluded. The three
  measured rounds rotate which model runs first. The timing table also records
  CPU seconds (user plus system) and the one-minute load average at the start
  of each run. The computer was shared with other workloads. The data come from one
  family and do not characterize the distribution of runtimes across families.

## Fixed design

There are three generators, two expected amounts of change (0.23 or 0.90)
and 48 independently simulated families per combination. An additional
pilot checked the code paths and did not enter the analysis. A family has
16 species and 32 gene tips. Four eight-tip blocks have the same topology,
with distinct species and gene names. A balanced binary tree connects them.
The root age is 400. Species branches span 100 time units.

Each block has two AB paralog clades separated by a duplication drawn
uniformly from ages 110–190, with independent terminal duplications in C
and D drawn from ages 10–90. Each family therefore has four internal and
eight terminal duplication ages. The remaining internal nodes are fixed
speciations. Branch rates have independent lognormal multipliers with
mean 1 and log standard deviation 0.2. Each family has a separate random
seed vector starting with 776031, study index 1, 128 codons, generator
index, change index and replicate. The NWKIT optimizer seed is 1.

All sequences descend from stationary root draws. The generator uses
SciPy matrix exponentials. The mean change per three nucleotides per
100 time units is 0.23 or 0.90, before drawing rate multipliers. The
four site rates are 0.15, 0.60, 1.05 and 2.20 with equal probabilities.
GY and ECMK07 draw one rate per codon. GTR draws one per nucleotide.
The GY generator has κ = 2.5, ω = 0.2 and position-specific base
frequencies. ECMK07 uses the empirical exchangeabilities and frequencies
bundled with NWKIT. The GTR generator treats the 384 nucleotides as
separate sites. See `experiment.py` for the exact parameter vectors.

GTR and GY fits use the same 384-base alignment. LG uses its 128-residue
translation under the standard genetic code. In the GTR-generated controls,
each stop triplet in a tip is masked as NNN for both DNA-based analyses
and X for LG. No coding generator can emit stops. These controls are
reported separately because masking depends on the sequence. There is
no LG-generated condition. This design asks what information is retained
by each representation of the same coding sequence. It does not isolate
a substitution matrix effect or benchmark arbitrary protein families.

The fits receive the correct rooted topology and a species map for LCA
reconciliation. No simulated gene branch lengths or duplication ages are
supplied. Every starting branch length is 0.1 for GTR and LG (in their
respective site units) or 0.3 for GY. Each fit estimates the unclocked
branch lengths and model parameters, including all four site rates and
weights, then uses exact sequence likelihood and conditional joint MAP.
There are three optimizer starts, a 1,000-iteration limit and no intervals.
The inference uses one sequence thread per fit with 10 families processed
concurrently in the original study. The separate timing test uses eight
sequence threads and runs one fit at a time.

## Analysis

The absolute difference between the estimated and true age is measured in
time units. Every duplication has a feasible span of 100. The MAE is the
mean absolute error across the specified ages and paired families. RMSE
is the square root of the similarly weighted mean squared error. Family
averages retain the 4:8 internal-to-terminal ratio. Summaries give each
included generating condition the same weight, even when the numbers
of completed families differ. `codon` pools the four GY and ECMK07
conditions. `all` also includes the two masked GTR controls.

A fit counts as successful if the command completes and the numerical
and output checks pass. Estimates near bounds and fits with diagnostic
flags stay in the comparison. Failures are recorded without replacing
families or changing starts. The matched analysis uses the same complete
families for all three models. The percentile bootstrap samples whole
families with replacement within conditions, keeping every paired fit
and every event together (50,000 draws, seed 671937). Intervals describe
Monte Carlo uncertainty in the performance comparison. They are not
uncertainty intervals for individual node ages.

## Environment

NWKIT 0.50.0, Apple M2 Max, 64 GiB RAM, macOS 27.0.1 arm64, Python
3.14.7, NumPy 2.5.5, SciPy 1.17.1, pandas 3.1.2, ETE 4.4.0,
Cython 3.3.2 and Matplotlib 3.11.2.
