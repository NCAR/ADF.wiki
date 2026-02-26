# Setting Up ADF on a New Machine

This guide covers how to install and configure ADF on a machine that does **not** have
pre-configured NCAR modules — i.e., any machine other than NCAR CISL systems
(Casper, Derecho) or CGD systems (Izumi, Hobart, etc.).

If you are on a CISL or CGD machine, see the
[Required software environment](https://github.com/NCAR/ADF/blob/main/README.md#required-software-environment)
section of the README instead.

---

## 1. Install Conda

ADF requires a Python 3.12 environment with several scientific packages.
The easiest way to manage this is with [conda](https://docs.conda.io/).

If you already have conda (Miniconda or Anaconda) installed, skip to [Step 2](#2-clone-adf).

### Install Miniconda (recommended)

Download and run the appropriate installer for your system from the
[Miniconda installer page](https://docs.conda.io/en/latest/miniconda.html).

**Linux:**
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

**macOS (Apple Silicon):**
```bash
curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-arm64.sh
bash Miniconda3-latest-MacOSX-arm64.sh
```

**macOS (Intel):**
```bash
curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh
bash Miniconda3-latest-MacOSX-x86_64.sh
```

Follow the prompts. When asked whether to initialize conda, choose **yes**.
Then reload your shell:
```bash
source ~/.bashrc   # or ~/.zshrc on macOS / zsh users
```

Verify the installation:
```bash
conda --version
```

---

## 2. Clone ADF

```bash
git clone https://github.com/NCAR/ADF.git
cd ADF
```

---

## 3. Create the ADF Python Environment

ADF provides a generic conda environment file — `env/conda_environment_generic.yaml` —
that works on any machine. This file includes all required Python packages **and** the
NCO tools needed by ADF.

```bash
conda env create -f env/conda_environment_generic.yaml
```

This will create a conda environment named `adf_v1.0.0`. The process may take several
minutes the first time.

Once it completes, activate the environment:
```bash
conda activate adf_v1.0.0
```

> **Note:** You will need to activate this environment each time you start a new shell
> session before running ADF.

### Manual installation (alternative)

If the environment file does not work on your system (e.g., a package is unavailable for
your platform), you can create the environment manually:

```bash
conda create -n adf_v1.0.0 python=3.12
conda activate adf_v1.0.0
conda install -c conda-forge \
    pyyaml scipy cartopy netcdf4 xarray matplotlib \
    pandas pint geocat-comp xesmf nco
conda install -c conda-forge uxarray xskillscore
```

---

## 4. Verify NCO Is Available

ADF uses the `ncrcat` command from the
[NCO (NetCDF Operators)](https://nco.sourceforge.net/) toolkit.
If you used the environment file above, NCO is already installed.

Check that it is available:
```bash
ncrcat --version
```

If `ncrcat` is not found, install NCO into the active conda environment:
```bash
conda install -c conda-forge nco
```

**macOS alternative:** If you prefer to use [Homebrew](https://brew.sh/) for NCO
rather than conda, you can install it system-wide with:
```bash
brew install nco
```
Note that if you use the Homebrew-installed NCO, make sure it is on your `PATH` when
running ADF (i.e., before activating the conda environment, or alongside it).

---

## 5. Configure and Run ADF

With the environment activated, follow the standard ADF run instructions:

1. Copy the example config file and edit it to point to your data directories:
   ```bash
   cp config_cam_baseline_example.yaml my_config.yaml
   # edit my_config.yaml with your paths and settings
   ```

2. Run ADF:
   ```bash
   ./run_adf_diag my_config.yaml
   ```

For full details on configuration options, see the
[ADF wiki](https://github.com/NCAR/ADF/wiki) and the
[ADF Tutorial](https://justin-richling.github.io/ADF-Tutorial/README.html).

---

## Troubleshooting

- **`conda env create` fails:** Try updating conda first with `conda update -n base conda`,
  then retry.
- **Package conflicts:** Try creating the environment with `mamba` (a faster conda
  solver): `conda install -n base mamba`, then `mamba env create -f env/conda_environment_generic.yaml`.
- **`ncrcat` not found at runtime:** Make sure the `adf_v1.0.0` conda environment is
  activated before running ADF.
- **Other issues:** Post on the [ADF Discussions page](https://github.com/NCAR/ADF/discussions).
