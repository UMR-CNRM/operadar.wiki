# OPERADAR — Installation Guide

OPERADAR requires **Python 3.12** and must be installed in an isolated virtual environment.  
This guide provides **copy-paste safe** instructions for both `venv` (standard Python) and `conda` (recommended for HPC systems).

## Prerequisites

- **Python 3.12** (verify with `python3 --version`)
- **Git**
- Either `venv` (included with Python) or `conda`/`mamba`

---

## Option A — Using `venv` + `pip` (Standard Python)

```bash
# 1. Create a directory for virtual environments (safe to re-run)
mkdir -p $HOME/virtual_envs
cd $HOME/virtual_envs

# 2. Create the virtual environment
python3 -m venv operadar_env

# 3. Activate it
source operadar_env/bin/activate

# 4. Verify (should point to .../operadar_env/bin/python)
which python

# 5. Upgrade packaging tools
pip install --upgrade pip wheel setuptools

# 6. Clone the repository
cd $HOME
git clone https://github.com/UMR-CNRM/operadar.git
cd operadar

# 7. Install dependencies
pip install -r requirements.txt

# 8. Install OPERADAR in editable mode (changes to source are immediately active)
pip install -e .

# 9. Verify installation
python -c "import operadar; print('OPERADAR imported successfully')"

# 10. Deactivate when finished
deactivate
```

---

## Option B — Using `conda` (Recommended for HPC)

```bash
# 1. Create the environment
conda create -n operadar_env python=3.12 -y

# 2. Activate it
conda activate operadar_env

# 3. Upgrade packaging tools
pip install --upgrade pip wheel setuptools

# 4. Clone the repository
cd $HOME
git clone https://github.com/UMR-CNRM/operadar.git
cd operadar

# 5. Install dependencies
pip install -r requirements.txt

# 6. Install OPERADAR in editable mode
pip install -e .

# 7. Verify installation
python -c "import operadar; print('OPERADAR imported successfully')"

# 8. Deactivate when finished
conda deactivate
```

---

## Quick Verification

To verify your installation later:

```bash
# Activate environment (choose one)
source $HOME/virtual_envs/operadar_env/bin/activate  # venv
# OR
conda activate operadar_env                          # conda

# Test import
python -c "import operadar; print(operadar.__file__)"
```

## Notes

- **Editable install** (`-e .`): This installs OPERADAR in development mode, so changes to the source code take effect immediately without reinstallation.
- **HPC systems**: Load your cluster's Python/Anaconda module before starting (e.g., `module load conda` or `module load anaconda3`).
- **Requirements location**: `requirements.txt` is located in the root of the cloned repository.

## Running OPERADAR

See the [Execution Guide](https://github.com/UMR-CNRM/operadar/wiki/Execution-of-operadar) for usage instructions.