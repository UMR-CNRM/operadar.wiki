# OPERADAR — Installation Guide

OPERADAR needs to be installed using a Python virtual environment.

This guide provides **copy-paste safe** installation instructions using either:

* `venv` + `pip`
* `conda` > (recommended on HPC systems)

---

## Prerequisites

* **Python 3.11 or newer**
* `git`
* One of:

  * Python `venv`
  * `conda`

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

# Install dependencies with fixed versions
pip install -r requirements.txt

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

[Running operadar](https://github.com/UMR-CNRM/operadar/wiki/Execution-of-the-forward-operator)