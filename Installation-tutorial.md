# **OPERADAR Installation Guide**

The OPERADAR software can be installed as a package on any server or locally. It is recommended to use a virtual environment for installation. Below are step-by-step instructions for installing OPERADAR, including quick copy-paste options.

---

## **Prerequisites**
- Python 3.11 or higher is required.
- Virtual environment management tools like `conda`, `venv`, or `mamba` are recommended.

**Note for HPCs at Météo-France:**  
Before installation, create a `.gitconfig` file in your home directory with the following content:
```
[http]
       sslVerify = false
```
Also, deactivate any pre-installed `conda` environment:
```bash
$ conda deactivate
```
## **Clone the OPERADAR Repository**  
   Clone the repository and navigate into it:  
   ```bash
   git clone https://github.com/UMR-CNRM/operadar.git
   ```  
  
## **Install operadar in a virtual environment**
Is is recommanded to create a virtual environment, outside of the operadar/ directory.

Choose one of the following methods to install operadar in a virtual environment. Both methods create a virtual environment named `operadar_env` and install the software in editable mode.

---

### **Option A: venv + pip (No conda)**

This option uses Python's built-in `venv` module and `pip` for installation. Works at CNRM for team servers (sxprecip)

```bash
# 1. Create and activate a virtual environment named operadar_env
mkdir venv
cd venv
python3.12 -m venv operadar_env
source operadar_env/bin/activate

# 2. Upgrade packaging tools and install dependencies from requirements.txt
cd operadar
pip install --upgrade pip setuptools wheel
pip install -r requirements.txt

# 3. Install OPERADAR in editable mode
pip install -e .

# 4. Quick smoke test
python -c "import operadar; print('operadar import OK')"

# Deactivate when done
deactivate
```

---

### **Option B: conda / mamba (Recommended when available)**

This option uses `conda` or `mamba` to create a virtual environment and `pip` for installing Python dependencies. Works at CNRM for HPC (belenos).

```bash
# Option 1: Create a minimal conda environment and use pip inside it
conda create -n operadar_env python=3.11 -y
conda activate operadar_env

# Option 2: Create the environment from environment.yml (if available)
# mamba env create -f environment.yml -n operadar_env
# or
# conda env create -f environment.yml -n operadar_env
# conda activate operadar_env

# Install Python dependencies and OPERADAR (use pip inside the conda env)
pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
pip install -e .

# Quick smoke test
python -c "import operadar; print('operadar import OK')"

# Deactivate when done
conda deactivate
```

---

4. **Install OPERADAR in Editable Mode**  
   Run the following command to install the package:  
   ```bash
   pip install -e .
   ```  
   After installation, an `operadar.egg-info` directory should appear at the root of the project.

5. **Verify Installation**  
   Run a quick test to ensure OPERADAR is installed correctly:  
   ```bash
   python -c "import operadar; print('operadar import OK')"
   ```

---

## **Running OPERADAR**
After installation, you can run OPERADAR using a configuration from `configFiles/template.py`:
```bash
python -m operadar <input_filename_without_path> <config_name> [--append] [--verbose]
```

---

## **Troubleshooting**
- If a package installation fails with `pip`, try using `conda` to install heavy dependencies (e.g., `netCDF4`).
- For detailed troubleshooting, refer to `TROUBLESHOOTING.md` in the repository.

---

This merged guide provides both quick copy-paste instructions and detailed steps for installing OPERADAR, ensuring flexibility for different user needs.