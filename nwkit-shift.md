## Overview

`nwkit shift` searches for changes in the evolutionary optimum of continuous
traits under Ornstein–Uhlenbeck (OU) models. Its regime assignments can be used
in downstream ancestral reconstruction with `nwkit asr`.

The command is available in the current default-branch source. Packaged releases
may lag behind it; check `nwkit --version` and `nwkit shift --help` in your
installation. The [current command guide](https://github.com/kfuku52/nwkit/blob/master/docs/guides/SHIFT.md)
and [native multivariate guide](https://github.com/kfuku52/nwkit/blob/master/docs/guides/NATIVE_SHIFT.md)
describe the supported options and experimental adoption limits.

## Selection modes

- `--selection calibrated` is the development default for a restricted univariate
  search on rooted, binary, ultrametric trees with 4–16 tips and at most two
  shifts. It repeats the candidate search in a parametric bootstrap. The tested
  scope is limited; power and known-error calibration remain research concerns.
- `--selection native` provides experimental native multivariate inference and
  larger research searches. It has not passed the production-adoption gates.
- `--selection ic` uses the separately installed kfl1ou R backend for the legacy
  single-trait information-criterion workflow. This mode requires R; the native
  modes do not.

Tip traits are supplied in a TSV keyed by `leaf_name`. Tree requirements,
missing-data support, and observation-error options depend on the selected
mode. Inferred shifts and shared optima should be interpreted conditional on
model assumptions and search/calibration limits.

## References

The papers below describe the OU model and related shift-detection methods.
They do not validate NWKIT’s new calibration procedure or establish equivalence
between its native implementation and l1ou, SURFACE, or PhylogeneticEM.

- Hansen, T.F. (1997). [Stabilizing Selection and the Comparative Analysis of Adaptation](https://doi.org/10.2307/2411186). *Evolution* 51:1341–1351. Foundation: OU models and adaptive optima.
- Butler, M.A.; King, A.A. (2004). [Phylogenetic Comparative Analysis: A Modeling Approach for Adaptive Evolution](https://doi.org/10.1086/426002). *The American Naturalist* 164:683–695. Foundation: multiple selective regimes in OU comparative models.
- Khabbazian, M.; Kriebel, R.; Rohe, K.; Ané, C. (2016). [Fast and accurate detection of evolutionary shifts in Ornstein–Uhlenbeck models](https://doi.org/10.1111/2041-210x.12534). *Methods in Ecology and Evolution* 7:811–824. Method underlying the l1ou lineage of the legacy backend: lasso-based shift detection and phylogenetic information criteria.
- Ingram, T.; Mahler, D.L. (2013). [SURFACE: detecting convergent evolution from comparative data by fitting Ornstein‐Uhlenbeck models with stepwise Akaike Information Criterion](https://doi.org/10.1111/2041-210x.12034). *Methods in Ecology and Evolution* 4:416–425. Related method: stepwise OU regime discovery and convergent optima; SURFACE is not an NWKIT backend.
- Bastide, P.; Ané, C.; Robin, S.; Mariadassou, M. (2018). [Inference of Adaptive Shifts for Multivariate Correlated Traits](https://doi.org/10.1093/sysbio/syy005). *Systematic Biology* 67:662–680. Related method: joint shift inference for correlated multivariate traits; PhylogeneticEM is not an NWKIT backend.
