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
Two executable named `Tmat` and `TmatInt` should have appeared. These executable are launched by the shell script `generate_tables.sh` located at the root of the project. Thus, tables can be generated for different frequency bands, either with the default configuration or your personal configuration. They are stored under the `tmatrix_generator/tables/` directory.
<!--- In `generate_tables.sh`, the creation of the tables is parallelized, and each output of the loop over the hydrometeor types is redirected in a `{band}_{hydrometeor}.log` file in the `./log/` directory. ---> 

Tables are created in a two-step process.
1) For a range of temperature, elevation, liquid water fraction (if applicable) and diameters, scattering coefficients of each hydrometeor class are computed and arranged in a first table by `Tmat`.
2) This first table is red by `TmatInt` and an integration over a given particle size distribution (PSD) is performed, so new tables are created as a function of the hydrometeor content. Here, the PSD is inherited from one the two French microphysics schemes : ICE3 (1-moment ; [Pinty and Jabouille, 1998](http://195.83.22.22/mesonh/dir_publication/pinty_jabouille_ams_ccp1998.pdf)) or LIMA (2-moments ; [Vié et al. (2016)](https://gmd.copernicus.org/articles/9/567/2016/) and [Taufour et al. (2024)](https://gmd.copernicus.org/articles/17/8773/2024/)). By default, tables are generated twice (once with ICE3 PSD and once with LIMA PSD).

## a. Default configuration
This mode creates the tables for a given frequency band and for all available hydrometeor types (some might be unavailable depending on the chosen band), based on the default configuration files.  These files **should not** be modified.

To generate the tables in C band, at the root of the project, run :
```
./generate_tables.sh --default --band C
```
Tables will be stored under `tmatrix_generator/tables/default/`, and named after the hydrometeor type, the frequency band, and the microphysics scheme used for the interpolation over the diameters. For example, `TmatCoefInt_ICE3_Crr` will be the table of scattering coefficients in rain, simulated with a C band radar and the ICE3 PSD.

### i. Available radar bands
| Name | Wavelength |
|:----:|:----------:|
|`W`| 3.15 mm |
|`K`| 8.40 mm |
|`X`| 31.9 mm |
|`C`| 53.2 mm |
|`S`| 106.2 mm |

### ii. Available hydrometeor types
| Shortcut | Corresponding type |
|:--------:|:------------------:|
|`cc`| cloud water |
|`rr`| rain |
|`gg`| graupel |
|`hh`| hail |
|`ss`| snow |
|`ii`| pristine ice |
|`wh`| wet hail |
|`wg`| wet graupel |

### iii. References
- default options for C bands are based on David et al. 2025
- default options for S bands are based on
- default options for X bands are based on
- default options for K bands are based on
- default options for W bands are based on

# OLD


1) Make sure you are in the `tmatrix_generator/` directory.
2) The parametrization for each hydrometeor type (density, axis ratio, etc) is defined in a txt file that you may need to modify accordingly to your needs : `tmatrix_generator/param/TmatParam_(radarBand)(hydrometeorType)`
3) To specify which radar band and hydrometeor types the lookup tables should be created, open `tmatrix_generator/src/Tmatrix.f`, search for `DO idtype` and `DO idband`. You can loop over all the band and hydrometeor types (`DO idxxx=minNumber,maxNumber`), or just a few combination of them, or only a single band and/or hydrometeor type (`DO idxxx=sameNumber,sameNumber`). In the following example, tables will be generated for C band only and for rain, snow, pristine ice, graupel, and wet graupel hydrometeor types.
   
4) To compile the `Tmatrix.f` code and create the `Tmat` executable, just do :
   ```
   make
   ```
   It should take a few moment to compile the code. Once it's done, check that `Tmat` is executable, and if not do :
   ```
   chmod u+x Tmat
   ```

5) You can now generate the lookup tables (for discrete diameters) for different hydrometeor types and different radar band ! 
   ```
   Tmat
   ```
   Each time you modify `Tmatrix.f`, you will need to update the `Tmat` executable with :
   ```
   make clean
   make
   ```
### 3. Creation of the lookup tables for discrete hydrometeor contents (integration over the PSD)
The previous step is mandatory, otherwise tables won't be created.
1) Open `tmatrix_generator/src/TmatInt.f90` and search for `DO idtype` and `DO idband`.
2) As in step 2.3, modify the loops to match those of `Tmatrix.f`. Given the previous example, we will have to loop over C band only and to loop over rain, snow, pristine ice, graupel, and wet graupel hydrometeor types.
3) Search for the `CCLOUD` variable and update the wanted microphysics scheme for the integration over the PSD by changing the name.
   ```fortran
   CCLOUD="ICE3" ! Possible microphysics : "ICE3", "LIMA" or "LIMT"
   ```
4) No more modifications are required, you can now compile the code and create another executable (don't forget to check if it is executable) :
   ```
   make -f makeTmatInt
   ```
5) You can now generate the lookup tables for discrete hydrometeor contents ! 
   ```
   TmatInt
   ```
   Each time you modify `TmatInt.f90`, you will need to update the `TmatInt` executable with :
   ```
   make -f makeTmatInt clean
   make 
   ```

### Executable (useful for sensitivity tests)
An executable is provided to facilitate table generation for a single hydrometeor type but different parameters combinations. You still need to complete step 1.5 (select one or multiple radar band but **only one** hydrometeor type), and step 7.
```
>>> $ ./execTmat.sh --help
----------------------------------------
 Executable to create the lookup tables 
----------------------------------------

Usage: ./execTmat.sh -hydro HYDRO -af ARfunc -av ARvalue -c CANTING -dsty DSTYfunc -riming RIMING -diel DIELfunc

  -hydro HYDRO   : rr, ii, gg, ss, tt, wg, hh, wh 
  -af ARfunc     : AUds, CNST, BR02, RYdg, RYwg
  -av ARvalue    : any value.
  -c CANTING     : any value.
  -dsty DSTYfunc : BR07, RHOX
  -riming RIMING : any value starting from 1 (1=unrimed)
  -diel DIELfunc : Liebe91, RY19dry, LBwetgr, MGwMA08
```
