# OPERADAR — Installation Guide

OPERADAR needs to be installed using a Python virtual environment. 
This guide provides **copy-paste safe** installation instructions using either `venv` or `conda` (recommended on HPC systems)

## Prerequisites

* **Python 3.11** (Python > 3.11 is not compatible for attenuation computation due to pyMPM package)

Check if python 3.11 available:
```bash
$ pyenv versions
  system
* 3.11.9 (set by /home/username/.python-version)
 ```
If not available :
 ```bash
pyenv install 3.11.9
 ```
* `git`
* One of: Python `venv` or `conda`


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
python3.11 -m venv ../operadar_env

# Activate it
source ../operadar_env/bin/activate

# Sanity check (should point to operadar_env)
which python
which pip

# Upgrade packaging tools
pip install --upgrade pip wheel

# Setuptools < 80 (needed for pyMPM package that includes a deprectaed module pkg_resources available until python3.11 only)
pip install setuptools==69.5.1

# Install dependencies with fixed versions
pip install -r requirements.txt

# Correct pyMPM 
in operadar_env/lib/python3.11/site-packages/pyMPM/__init__.py
replace:

`from MPM import *` by `from .MPM import *`

# Install OPERADAR in editable mode
pip install -e .

# Smoke test
python -c "import operadar; print('operadar import OK')"

deactivate
```

---

## Option B — Install with `conda` (recommended on HPC)

```bash
conda create -n operadar_env python=3.11 -y
conda activate operadar_env

pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
pip install -e .

python -c "import operadar; print('operadar import OK')"

conda deactivate
```

---

## Running OPERADAR

[Execution of operadar](https://github.com/UMR-CNRM/operadar/wiki/Execution-of-operadar)