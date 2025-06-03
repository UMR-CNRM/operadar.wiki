To work properly, the forward operator needs to have access to lookup tables. The codes that generate the tables are in Fortran, and require the installation of a Fortran compiler. There is one table per hydrometeor type and per frequency band.

# 1. Fortran compiler installation
For this installation, we will use the `lapack` library.
1) First, clone the last version of `lapack` ([check here](https://github.com/Reference-LAPACK/lapack)).
   ```
   cd tables_generator/src
   mkdir libFortran
   cd libFortran
   git clone https://github.com/Reference-LAPACK/lapack.git
   ```
2) To compile the library, you need a `make.inc` file. Multiple examples of such a configuration file are available in the `INSTALL` folder, or you can simply use the `make.inc.example`. Still in the `lapack/` directory do :
   ```
   cp make.inc.example make.inc
   make
   ```
   When the installation is completed, you should see on your terminal :
   ```
               -->   LAPACK TESTING SUMMARY  <--
      Processing LAPACK Testing output found in the TESTING directory
   SUMMARY             	nb test run numerical error   other error  
   ================   	===========	=================	================  
   REAL             	   1569648		0	(0.000%)	      0	(0.000%)	
   DOUBLE PRECISION	   1570470		0	(0.000%)	      0	(0.000%)	
   COMPLEX          	   980455		0	(0.000%)	      0	(0.000%)	
   COMPLEX16         	1030797		0	(0.000%)	      0	(0.000%)	

   --> ALL PRECISIONS	5151370		0	(0.000%)	      0	(0.000%)
   ```
3) Go back to `src/` and open both `makefile_createTable` and `makefile_integrationOverPsd`. Make sure the `LIBS` variable points to the previously installed version of `lapack` :
   ```shell
   LIBS = -L ./libFortran/lapack -llapack -lrefblas
   ```
   NOTE : You can install `lapack` wherever you like, but you need to check that the path specified in both files corresponds to your installation.

# 2. Creation of the lookup tables

Now that a compiler is installed, in `tmatrix_generator/src/`, compile the Fortran codes thanks to the makefiles. To do so, run these two commands :
```
make -f makefile_createTable
make -f makefile_integrationOverPsd
```
Two executable named `Tmat` and `TmatInt` should have appeared. These executable are launched by the shell script `generate_tables.sh` located at the root of the project. 
In `generate_tables.sh`, the creation of the tables is parallelized, and each output of the loop over the hydrometeor types is redirected in a `{band}_{hydrometeor}.log` file in the `./log/` directory.
Tables can be generated for different frequency bands, either with the default configuration or your personal configuration. They are stored under `tmatrix_generator/tables/` directory.

Tables are created in a two-step process.
1) For a range of temperature, elevation, liquid water fraction (if applicable) and diameters, scattering coefficients of an hydrometeor class are computed and arranged in a first table by `Tmat`.
2) This first table is read by `TmatInt` and an integration is performed

By default, the integration is performed
- Available radar bands : `C`, `S`, `X`, `W`, `K`
- Available hydrometeor types : rain `rr`, cloud water `cc`, graupel `gg`, hail `hh`, snow `ss`, pristine ice `ii`, wet hail `wh`, wet snow `ws`, wet graupel `wg`.

## a. Default configuration
This mode allows to create the tables for one frequency band and for all hydrometeor types (some might be unavailable depending on the chosen band), based on the default configuration files.  These files **should not** be modified.

To generate the tables in C band, at the root of the project, run :
```
./generate_tables.sh --default --band C
```
Tables will be stored under `tmatrix_generator/tables/default/`, and named after the hydrometeor type, the frequency band, and the microphysics scheme used for the interpolation over the diameters.

References :
- default options for C bands are based on David et al. 2025
- default options for S bands are based on
- default options for X bands are based on
- default options for K bands are based on
- default options for W bands are based on
