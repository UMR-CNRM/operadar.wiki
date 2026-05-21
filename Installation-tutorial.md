# OPERADAR — Installation Guide

OPERADAR requires **Python 3.12** and must be installed in an isolated virtual environment.  
This guide provides **copy-paste safe**, step-by-step instructions for both `venv` (standard Python) and `conda` (recommended for HPC systems).

## Prerequisites

- **Python 3.12** (verify with `python3 --version`)
- Either `venv` (included with Python) or `conda`/`mamba`
- **Git**
- For HPC at Météo France (belenos), add in the `.gitconfig` file :
```bash
[http]
        sslVerify = false
```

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

7. **Install OPERADAR in editable mode** (changes to source code are immediately active):
   ```bash
   pip install -e .
   ```

8. **Verify the installation**:
   ```bash
   python -c "import operadar; print('OPERADAR imported successfully')"
   ```

9. **Deactivate when finished** (optional):
    ```bash
    deactivate
    ```

---

## Option B — Using `conda` (Recommended for HPC)

0. **Load python3.12**:
   ```bash
   module load python/3.12.12
   ```

1. **Create a directory for virtual environments** (safe to re-run):
   ```bash
   mkdir -p $HOME/virtual_envs
   cd $HOME/virtual_envs
   ```

2. **Create the environment**:

   ```bash
   conda create -n operadar_env python=3.12 -y
   ```

3. **Activate the environment**:
   ```bash
   conda activate operadar_env
   ```

4. **Upgrade packaging tools**:
   ```bash
   pip install --trusted-host pypi.org --trusted-host pypi.python.org --trusted-host files.pythonhosted.org --upgrade pip wheel setuptools
   ```

5. **Clone the repository**:
   ```bash
   cd $HOME
   git clone https://github.com/UMR-CNRM/operadar.git
   cd operadar
   ```

6. **Install OPERADAR in editable mode with fixed packages for belenos**:
   ```bash
   pip install --trusted-host pypi.org --trusted-host pypi.python.org --trusted-host files.pythonhosted.org -e ".[belenos]"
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


## Running OPERADAR

See the [Execution Guide](https://github.com/UMR-CNRM/operadar/wiki/Execution-of-operadar) for detailed usage instructions.