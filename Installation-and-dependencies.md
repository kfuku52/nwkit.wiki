## Version scope

This wiki follows the current default-branch source. Packaged releases may lag
behind it; use `nwkit --version` to confirm which version is installed before
using recently documented features.

## Installation

NWKIT requires [Python 3.10 or later](https://www.python.org/). Install the
packaged release from Bioconda:

```bash
conda install bioconda::nwkit
```

To use the current default-branch source instead:

```bash
python -m pip install git+https://github.com/kfuku52/nwkit
```

Then confirm the installed version and list subcommands:

```bash
nwkit --version
nwkit --help
```

Use `nwkit SUBCOMMAND --help` for command-specific options, for example `nwkit annotate --help`. Long option names shown in help use kebab-case. Historical snake_case spellings remain accepted for compatibility but emit a deprecation warning.

## Dependencies

NWKIT depends on the following packages. `pip install` automatically installs them, so no separate installation is necessary.

* [ete4](https://github.com/etetoolkit/ete) (v4.4.0 or later)
* [defusedxml](https://github.com/tiran/defusedxml)
* [pandas](https://pandas.pydata.org/)
* [requests](https://requests.readthedocs.io/)
* [urllib3](https://urllib3.readthedocs.io/)
* [numpy](https://numpy.org/)
* [SciPy](https://scipy.org/)
* [Matplotlib](https://matplotlib.org/)
* [Pillow](https://python-pillow.github.io/)

Biopython is not a runtime dependency as of NWKIT 0.29.0. `nwkit intersection` now reads and writes FASTA with NWKIT's built-in parser. The sequence interface intentionally accepts FASTA only; see [`nwkit intersection`](https://github.com/kfuku52/nwkit/wiki/nwkit-intersection).

## Optional dependencies for `nwkit image`

Raster resizing, trimming, and canvas operations use Pillow, which is a normal
dependency. Rasterizing an SVG source to PNG or JPG, including SVG tip images
rendered by `nwkit draw`, additionally requires CairoSVG and the native Cairo
library. Install the native library first (for example,
`brew install cairo libffi` on macOS or
`sudo apt-get install libcairo2 libffi-dev` on Debian/Ubuntu), then install the
image extra from GitHub:

```bash
pip install "nwkit[image] @ git+https://github.com/kfuku52/nwkit.git"
```

From an existing source checkout, use `pip install -e ".[image]"`. If NWKIT
was installed from Bioconda, install the native Cairo library and then run
`pip install CairoSVG` in the same environment.

## Optional dependencies for adaptive dating

[`nwkit mcmctree-run`](https://github.com/kfuku52/nwkit/wiki/nwkit-mcmctree-run) requires the upstream PAML `mcmctree` and `Rscript` executables on PATH, with the R package `posterior` installed. IQ-TREE can prepare the required approximate-likelihood inputs.
