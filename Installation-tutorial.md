# OPERADAR — Installation Guide

OPERADAR requires **Python 3.12** and must be installed in an isolated virtual environment.  
This guide provides **copy-paste safe**, step-by-step instructions for both `venv` (standard Python) and `conda` (recommended for HPC systems).

## Prerequisites

- **Python 3.12** (verify with `python3 --version`)
- **Git**
- Either `venv` (included with Python) or `conda`/`mamba`

---

## Option A — Using `venv` + `pip` (Standard Python)

1. **Create a directory for virtual environments** (safe to re-run):
   ```bash
   mkdir -p $HOME/virtual_envs
   cd $HOME/virtual_envs
   ```

2. **Create the virtual environment**:
   ```bash
   python3 -m venv operadar_env
   ```

3. **Activate the environment**:
   ```bash
   source operadar_env/bin/activate
   ```

4. **Verify the activation** (it should point to `.../operadar_env/bin/python`):
   ```bash
   which python
   ```

5. **Upgrade packaging tools**:
   ```bash
   pip install --upgrade pip wheel setuptools
   ```

6. **Clone the repository**:
   ```bash
   cd $HOME
   git clone https://github.com/UMR-CNRM/operadar.git
   cd operadar
   ```

7. **Install the dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

8. **Install OPERADAR in editable mode** (changes to source code are immediately active):
   ```bash
   pip install -e .
   ```

9. **Verify the installation**:
   ```bash
   python -c "import operadar; print('OPERADAR imported successfully')"
   ```

10. **Deactivate when finished** (optional):
    ```bash
    deactivate
    ```

---

## Option B — Using `conda` (Recommended for HPC)

1. **Create the environment**:
   ```bash
   conda create -n operadar_env python=3.12 -y
   ```

2. **Activate the environment**:
   ```bash
   conda activate operadar_env
   ```

3. **Upgrade packaging tools**:
   ```bash
   pip install --upgrade pip wheel setuptools
   ```

4. **Clone the repository**:
   ```bash
   cd $HOME
   git clone https://github.com/UMR-CNRM/operadar.git
   cd operadar
   ```

5. **Install the dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

6. **Install OPERADAR in editable mode**:
   ```bash
   pip install -e .
   ```

7. **Verify the installation**:
   ```bash
   python -c "import operadar; print('OPERADAR imported successfully')"
   ```

8. **Deactivate when finished** (optional):
   ```bash
   conda deactivate
   ```

---

## Quick Verification

To verify your installation in a new terminal later:

1. **Activate your environment** (choose the one you used):
   *If you used `venv`:*
   ```bash
   source $HOME/virtual_envs/operadar_env/bin/activate
   ```
   *If you used `conda`:*
   ```bash
   conda activate operadar_env
   ```

2. **Test the import**:
   ```bash
   python -c "import operadar; print(operadar.__file__)"
   ```

---

## Notes

- **Editable install** (`-e .`): This installs OPERADAR in development mode, so changes to the source code take effect immediately without needing to reinstall.
- **HPC systems**: Remember to load your cluster's Python/Anaconda module before starting (e.g., `module load conda` or `module load anaconda3`).
- **Requirements location**: The `requirements.txt` file is located in the root folder of the cloned repository.

## Running OPERADAR

See the [Execution Guide](https://github.com/UMR-CNRM/operadar/wiki/Execution-of-operadar) for detailed usage instructions.