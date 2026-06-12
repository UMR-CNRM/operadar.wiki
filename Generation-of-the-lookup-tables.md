To work properly, the forward operator needs to have access to lookup tables. The codes that generate the tables are in Fortran, and require the installation of a Fortran compiler. There is one table per hydrometeor type and per frequency band (combinations among those available, see [here](https://github.com/UMR-CNRM/operadar/wiki#available-radar-bands)).

# 1. Fortran compiler installation
For this installation, we will use the `lapack` library.
1) First, clone the last version of `lapack` ([check here](https://github.com/Reference-LAPACK/lapack)).
   ```
   cd tables_generator/src
   mkdir libFortran
   cd libFortran
   git clone https://github.com/Reference-LAPACK/lapack.git
   ```
2) To compile the library, you need a `make.inc` file. Multiple examples of such a configuration file are available in the `INSTALL` folder, or you can simply use the `make.inc.example`. Go to the `lapack/` directory and do :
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
   :pencil2: NOTE : You can install `lapack` wherever you like, but you need to check that the path specified in both files corresponds to your installation.

# 2. Creation of the lookup tables

Now that a compiler is installed, in `tables_generator/src/`, compile the Fortran codes thanks to the makefiles. To do so, run these two commands :
```
make -f makefile_createTable
make -f makefile_integrationOverPsd
```
Two executable named `Tmat` and `TmatInt` should have appeared. Once it's done, check that they are both executable. If not, use `chmod u+x Tmat` and `chmod u+x TmatInt`.  
These executable are launched by the shell script `generate_tables.sh` located at the root of the project. Thus, tables can be generated for different frequency bands, either with the default configuration or your personal configuration. They are stored under the `tables_generator/tables/` directory.
<!--- In `generate_tables.sh`, the creation of the tables is parallelized, and each output of the loop over the hydrometeor types is redirected to a `{band}_{hydrometeor}.log` file in the `./log/` directory. ---> 

Tables are created in a two-step process.
1) For a range of temperature, elevation, liquid water fraction (if applicable) and diameters, scattering coefficients of each hydrometeor class are computed and arranged in a first table by `Tmat`.
2) This first table is red by `TmatInt` and an integration over a given particle size distribution (PSD) is performed, so new tables are created as a function of the hydrometeor content. Here, the PSD is inherited from one of the two French microphysics schemes : ICE3 (1-moment ; [Pinty and Jabouille, 1998](http://195.83.22.22/mesonh/dir_publication/pinty_jabouille_ams_ccp1998.pdf)) or LIMA (2-moments ; [Vié et al. (2016)](https://doi.org/10.5194/gmd-9-567-2016) and [Taufour et al. (2024)](https://doi.org/10.1002/qj.3283)). Currently, tables are generated twice (once with ICE3 PSD and once with LIMA PSD).

## a. Default configuration
This mode creates the tables for a given frequency band and for all hydrometeor types (some might be unavailable depending on the chosen band), based on the default configuration files.  These files **should not** be modified.

To generate the tables in C band, at the root of the project, run :
```
./generate_tables.sh --default --band C
```
or
```
nohup ./generate_tables.sh --default --band C > resuCband 2>&1 &
```
Tables will be stored under `tables_generator/tables/default/` and named after the hydrometeor type, the frequency band, and the microphysics scheme used for the interpolation over the diameters. For example, `TmatCoefInt_ICE3_Crr` will be the table of scattering coefficients in rain, simulated by a C band radar and with the ICE3 PSD.

:pencil2: NOTE : The default configuration for C band contains the options selected in [David et al., 2025](https://doi.org/10.5194/egusphere-2025-685).

## b. Customized configuration
To increase the program's flexibility, you are allowed to modify, for each hydrometeor class and frequency band combination, the parameters used to compute the tables. These files are stored in the `tables_generator/param/` folder, and named as follows : `TmatParam_{band}{hydrometeor}`. **Please do not modify** the `TmatParam_*_default` files.  
If you take a closer look at the `TmatParam_Crr` file, you will see that all options are filled in, and are similar to the default configuration file. You can refer to the next section to learn more about the available parameterizations.

To use these customized files (e.g. for band C), run
```
./generate_tables.sh --newConf nameOfMyNewConf --band C
```
Tables will be stored under `tables_generator/tables/nameOfMyNewConf/` and still named `TmatCoefInt_{microphysics}_{band}{hydrometeor}`.

# Parameterization options and references
`TmatParam_{band}{hydrometeor}` are used to launch the creation of the tables for individual hydrometeor type and frequency band. All files contain the following parameterization options that you may want to adjust for a customized configuration of the radar forward operator. Please note that some options are only available for specific types of hydrometeor.

| Key | Description | Used for | Options |
| :---: | --- | :---: | --- |
|`canting`|Turn on/off the oscillation of the particle|all hydrometeors|<ul><li>`nocant`= no canting</li><li>`analyt`= canting based on the analytical solutions of Ryzhkov et al. 2011</li></ul>|
|`sigbeta`|Standard deviation of the canting angle.<br>If canting is turned off, this parameter will have no effect|all hydrometeors|Any float value (in degree)|
|`DIEL`|Complex dielectric function|all hydrometeors|<ul><li>Only applicable for `rr` :</li><ul><li>`Liebe91` [Liebe et al. (1991)](https://doi.org/10.1007/BF01008897)</li></ul><li>Applicable for `ss`, `gg`, `ii`, `hh` :</li><ul><li>`RY19dry` [Ryzhkov et al. (2019)](https://doi.org/10.1007/978-3-030-05093-1_4)</li></ul><li>Applicable for wet hydrometeors (`wg`, `wh`) :</li><ul><li>`LBwetgr` [Le Bastard (2019)](https://theses.hal.science/tel-04169882v1)</li></ul><li>Applicable for all hydrometeors :</li><ul><li>`MGwMA08` [Matrosov (2008)](https://doi.org/10.1109/TGRS.2008.915757) using the Maxwell Garnett weighted rule</li></ul></ul>|
|`ARfunc`| Axis ratio function |all hydrometeors|<ul><li>Only applicable for `rr`:</li> <ul><li>`BR02` [Brandes et al. (2002)](https://doi.org/10.1175/1520-0450(2002)041%3C0674:EIREWA%3E2.0.CO;2)</li></ul><li>Only applicable for `ss`:</li><ul><li>`AUds` [Augros et al. (2016)](https://doi.org/10.1002/qj.2572)</li></ul><li>Applicable for `gg` and `hh` :</li> <ul><li>`RYdg` [Ryzhkov et al. (2011)](https://doi.org/10.1175/2010JAMC2363.1)</li></ul><li>Applicable for wet hydrometeors (`wg`, `wh`) :</li><ul><li>`RYwg` [Ryzhkov et al. (2011)](https://doi.org/10.1175/2010JAMC2363.1)</li></ul><li>Applicable for all hydrometeors :</li> <ul><li>`CNST` constant axis ratio</li></ul></ul>|
|`ARcnst`| Axis ratio value |all hydrometeors|Any float value (no unit)|
|`DSTYfunc`|Density function|all hydrometeors|<ul><li>Only applicable for `ss` :<ul><li>`ZA05`= [Zawadzki et al. (2005)](https://doi.org/10.1175/JAS3563.1) --> the density formula is multiplied by `Frim` </li> <li>`BR07`= [Brandes et al. (2007)](https://doi.org/10.1175/JAM2489.1) climatological relationship</li> <li>`LS15`= [Leinonen and Szyrmer (2015)](https://doi.org/10.1002/2015EA000102) --> the selection of their density model (A or B) is based on `Frim` parameter. </li></ul></li><li>Applicable for all hydrometeors :<ul><li>`RHOX`= classic density calculation (mass/volume)</li></ul></li></ul>|
|`Frim`|Degree of riming|`ss`|This parameter is used in conjunction with the `DSTYfunc` (when applicable):<ul><li>Unrimed snow :</li><ul><li>`Frim=1` + `DSTYfunc=ZA05` (green plain curve in <a href="#rho-D_fig">Figure 1</a>) or `DSTYfunc=LS15` (red plain curve in <a href="#rho-D_fig">Figure 1</a>)</li></ul><li>Rimed snow :</li><ul><li>`Frim > 1` + `DSTYfunc=ZA05` (e.g. green dashed curve for `Frim=20` in <a href="#rho-D_fig">Figure 1</a>)</li><li>`1<Frim<3` + `DSTYfunc=LS15` : use the formula of model A (red dashed curve in <a href="#rho-D_fig">Figure 1</a>)</li><li>`Frim>3` + `DSTYfunc=LS15` : use the formula of model B (red pointed curve, not visible in <a href="#rho-D_fig">Figure 1</a>)</li></ul></ul>|
|`LAM`|Wavelength|all hydrometeors|Any float value (in mm) that matches with the `band` argument (second line in the configuration file).|

:hammer: **N.B.** The parameters `ELEV`, `Tc`, `expD`, `Fw` + `min`, `max` or `step` (e.g. `ELEVmin` `ELEVmax` `ELEVstep`) are used to compute the scattering coefficients over a range of elevations, temperatures, diameters, and liquid water fraction. For instance, `ELEVmin=0` `ELEVmax=90` `ELEVstep=90` will produce tables with only `0` or `90°` elevation angles (simulate horizontal or vertical pointing radar). 

***

<a name="rho-D_fig"> <img src="https://github.com/user-attachments/assets/938d2079-e345-4049-842b-9b7fffd81e94"> </a>
<p align=center>
<strong>Figure 1 : Different density-diameter relationships implemented in OPERADAR. Diameters (x-axis) are in mm.</strong>
<br>This figure has been realized with the online plot tool Desmos.</p>

***

