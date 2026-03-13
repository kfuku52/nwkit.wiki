## Installation
NWKIT runs on [python 3](https://www.python.org/) and uses [pip](https://pypi.org/project/pip/) for installation.
```
# Installation with pip
pip install git+https://github.com/kfuku52/nwkit

# This should show complete options
nwkit -h 
```

## Dependencies
NWKIT depends on the following packages. `pip install` automatically installs them, so no separate installation is necessary.
* [ete4](https://github.com/etetoolkit/ete) (v4.4.0 or later)
* [biopython](https://biopython.org/)
* [pandas](https://pandas.pydata.org/)
* [requests](https://requests.readthedocs.io/)
* [numpy](https://numpy.org/)

## Optional dependencies for `nwkit image`
Image post-processing options such as `--output_format`, `--max_edge`, `--canvas`, and `--trim` require the optional image extras:
```
pip install "nwkit[image]"
```
