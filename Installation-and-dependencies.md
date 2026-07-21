## Installation

NWKIT requires [Python 3.10 or later](https://www.python.org/) and uses [pip](https://pypi.org/project/pip/) for installation.

```bash
# Install the current source from the default branch
pip install git+https://github.com/kfuku52/nwkit

# Confirm the installed version and list subcommands
nwkit --version
nwkit --help
```

Use `nwkit SUBCOMMAND --help` for command-specific options, for example `nwkit annotate --help`. Long option names shown in help use kebab-case. Historical snake_case spellings remain accepted for compatibility but emit a deprecation warning.

## Dependencies

NWKIT depends on the following packages. `pip install` automatically installs them, so no separate installation is necessary.

* [ete4](https://github.com/etetoolkit/ete) (v4.4.0 or later)
* [pandas](https://pandas.pydata.org/)
* [requests](https://requests.readthedocs.io/)
* [numpy](https://numpy.org/)
* [SciPy](https://scipy.org/)
* [Matplotlib](https://matplotlib.org/)

Biopython is not a runtime dependency as of NWKIT 0.29.0. `nwkit intersection` now reads and writes FASTA with NWKIT's built-in parser. The sequence interface intentionally accepts FASTA only; see [`nwkit intersection`](https://github.com/kfuku52/nwkit/wiki/nwkit-intersection).

## Optional dependencies for `nwkit image`

Image post-processing options such as `--output-format`, `--max-edge`, `--canvas`, and `--trim` require the optional image extras:

```bash
pip install "nwkit[image]"
```
