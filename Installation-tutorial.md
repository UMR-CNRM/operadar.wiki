The OPERADAR software can be installed as a package, on any server or locally.

**NOTE :** It is easier to work with virtual environments. Here we present the installation with anaconda, but using any module to create a virtual environment will do the trick. The installation can also be realised with `pip`.

# Pre-steps (only for HPCs at Météo-France)
Create a .gitconfig file (on your home directory) with :
```
[http]
       sslVerify = false
```
And deactivate the pre-installed conda environment :
```
$ condam
```

# Installing in a virtual environment
1) Create a virtual environment. Let's named it "myenv". `operadar` requires at least Python 3.11 :
   ```
   $ conda create -n myenv python=3.11
   ```
   or
   ```
   $ python3 -m venv ~/myenv
   ```
2) Activate the environment with
   ```
   $ conda activate myenv
   ```
   or 
   ```
   $ source ~/myenv/bin/activate
   ```

3) Install the following dependencies...
   ```
   $ conda install pandas xarray netCDF4 numpy h5py
   ```
   ...as well as the [EPyGrAM package](https://github.com/UMR-CNRM/EPyGrAM) (only available with `pip`).
   ```
   $ pip install epygram
   ```
   CAREFUL : You may need to install `matplotlib` and `cartopy`, but it seems to generate incompatibilities with `numpy`. To solve the issue, the currently proposed solution is either to remove the plot directory of `operadar`, or update `numpy` to its last version. This is a temporary solution and the issue will be fixed later.
3) Now, clone the `operadar` repository
   ```
   $ git clone https://github.com/UMR-CNRM/operadar.git
   $ cd operadar
   >>> $ tree -L 1
   .
   ├── configFiles
   ├── exec_operadar.sh
   ├── generate_tables.sh
   ├── operadar
   ├── plot_tools
   ├── tables_generator
   ├── README.md
   ├── requirements.txt
   └── setup.py
   ```
4) Installing the package with `pip install -e .` should create an `operadar.egg-info` directory at the root of the project.
   ```
   >>> $ tree -L 1
   .
   ├── configFiles
   ├── exec_operadar.sh
   ├── generate_tables.sh
   ├── operadar
   ├── operadar.egg-info  # HERE #
   ├── plot_tools
   ├── tables_generator
   ├── README.md
   ├── requirements.txt
   └── setup.py
   ```