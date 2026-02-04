# OPERADAR — Installation Guide

OPERADAR can be installed locally or on compute servers using a Python virtual environment.
We strongly recommend **not** installing it into a system-wide Python.

This guide provides **copy-paste safe** installation instructions using either:

* `venv` + `pip`
* `conda` / `mamba` (recommended on HPC systems)

---

## Prerequisites

* **Python 3.11 or newer**
* `git`
* One of:

  * Python `venv`
  * `conda` or `mamba`

> ⚠️ On many Linux systems (Debian/Ubuntu, HPC), Python is *externally managed*.
> Installing packages without a virtual environment will fail.

---

## SSH Setup for GitHub

1. **Check for existing SSH keys**:

```bash
ls -al ~/.ssh
```

2. **Generate a new SSH key if you don't have one** (default filename `~/.ssh/id_rsa`):

```bash
ssh-keygen
```

Press **Enter** to accept the default file location and optionally set a passphrase.

3. **Copy the public key** to GitHub:

```bash
cat ~/.ssh/id_rsa.pub
```

Paste the output in **GitHub > Settings > SSH and GPG keys > New SSH key**.

---

## Clone the Repository (SSH)

```bash
git clone git@github.com:UMR-CNRM/operadar.git
```
```bash
cd operadar
```

---

## Option A — Install with `venv` + `pip` (no conda)

This method uses Python’s built-in virtual environment.
The virtual environment is created **outside** the repository directory.

```bash
# Create a virtual environment outside the system Python
python3 -m venv ../operadar_env

# Activate it
source ../operadar_env/bin/activate

# Sanity check (should point to operadar_env)
which python
which pip

# Upgrade packaging tools
pip install --upgrade pip setuptools wheel

# Install dependencies
pip install -r requirements.txt

# Install OPERADAR in editable mode
pip install -e .

# Smoke test
python -c "import operadar; print('operadar import OK')"

deactivate
```

---

## Option B — Install with `conda` / `mamba` (recommended on HPC)

```bash
conda create -n operadar_env python=3.11 -y
conda activate operadar_env

pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
pip install -e .

python -c "import operadar; print('operadar import OK')"

conda deactivate
```

> If some dependencies fail to install with `pip`, consider installing heavy
> scientific packages (e.g. `netCDF4`, `cartopy`, `pyproj`) from `conda-forge`
> before retrying.

---

## Running OPERADAR

```bash
python -m operadar <input_filename_without_path> <config_file> [--append] [--verbose]
```

Example:

```bash
python -m operadar input_data configFiles/template.py --verbose
```

---

## Troubleshooting

### ❌ `externally-managed-environment` error

```text
error: externally-managed-environment
```

✔️ Solution:

* Make sure a **virtual environment is activated**, or
* Use **conda/mamba**

❌ Do **not** install system-wide packages on shared machines.

---

## Notes for HPC / Institutional Systems

* Always use a **virtual environment or conda environment**
* Avoid system Python installations
* Follow your local documentation to load Python modules if required

---

## Development Installation

Editable mode (`pip install -e .`) is already used in the steps above and is suitable
for development and testing.

After installation, an `operadar.egg-info` directory should appear in the repository root.

---

## License & Contributions

See the repository for license information and contribution guidelines.

---