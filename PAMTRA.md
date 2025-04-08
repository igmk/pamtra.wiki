Welcome to the pamtra wiki! This is wiki has 2 purposes:
1. Act as a fallback solution when readthedocs fails
2. Provide quick and easy installation instructions using pip

# INSTALLATION
## Using pip
If you run python>=3.12 this is your only chance, but the approach has been tested already on lower python versions. Alternatively you can still run the Makefile-based installation. This approach has the advantage of not messing with your PYTHONPATH and your .bashrc and it also provides an easy and clean way to uninstall pyPamtra

First of all, if you have a previous installation of pyPamtra you might want to check your .bashrc file and edit its addition of the local lib/ folder to the PYTHONPATH. If you still want to keep that, it might be good to delete/rename the pyPamtra-related files under your local lib/ folder such that they do not cause conflicts.

### Linux-based (Ubuntu example)
It is recommended, as always, to test installation on a dedicated python environment first:
```bash
sudo apt install python3-venv
python3 -m venv pamtraenv
source pamtraenv/bin/activate
```
Some libraries
```bash
sudo apt install git gfortran libopenblas-dev libfftw3-dev libnetcdff-dev
```
Few python packages
```
pip install numpy scipy matplotlib netcdf4 xarray meson numexpr cython
```
Now it is time to download and install pamtra. cd where you want to store the pamtra source code
```bash
git clone https://github.com/igmk/pamtra.git
cd pamtra
pip install .
```
ENJOY

### MACs

From this [HINT](https://github.com/igmk/pamtra/issues/52#issuecomment-2727506602)
```bash
brew install openblas
brew install pkgconf
brew install netcdf
brew install fftw
export PKG_CONFIG_PATH="/opt/homebrew/opt/openblas/lib/pkgconfig"
env CC=gcc-14 pip install .
```


