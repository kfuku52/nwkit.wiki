## Installation
NWKIT requires [Python 3.10 or later](https://www.python.org/) and uses [pip](https://pypi.org/project/pip/) for installation.

```
# Installation with pip
pip install git+https://github.com/kfuku52/nwkit

# This should show complete options
nwkit -h 
```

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
Image post-processing options such as `--output_format`, `--max_edge`, `--canvas`, and `--trim` require the optional image extras:

```
pip install "nwkit[image]"
```
