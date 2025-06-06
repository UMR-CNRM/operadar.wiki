# Description of the software
This radar forward operator is developed by the researchers of the National Centre for Meteorological Research (CNRM).

The software is designed to compute synthetic dual-polarization variables as well as the specific attenuation at orthogonal polarizations in a 3D grid.
It is adapted to read and manipulate AROME and MesoNH model files and currently requires a repository of lookup tables.

# OPERADAR in a glimpse
###  INPUTs
To work properly `operadar` requires the following elements or files : 
* Model file (`.fa` for AROME files or `.nc` for MesoNH)
* Configuration file
* Lookup tables (created beforehand with the table generator executable). For colleagues at the CNRM, the tables can be found on Belenos at `/home/augros/TmatCoefInt_SCXW/`

### OUTPUTs
The output fields are stored in a `.nc` file. An `--append` option is available to write the dual-pol fields into the input model file (see [Execution of the forward operator](https://github.com/UMR-CNRM/operadar/wiki/Execution-of-the-forward-operator) for more).
* X/Y grid horizontal coordinates (1D)
* model pressure levels vertical coordinates (1D)
* latitude/longitude fields (2D)
* dual-pol variables : $Z_{H}$, $Z_{DR}$, $K_{DP}$, $\rho_{HV}$ (3D)
* specific attenuation : $A_{H}$, $A_{V}$ (3D)
* temperature, altitude, contents and concentrations fields (3D)
* dataset attributes such as the horizontal resolution, the options used to compute the mixed-phase or simulate the radar data.

### Available radar bands
| Name | Wavelength |
|:----:|:----------:|
|`W`| 3.15 mm |
|`K`| 8.40 mm |
|`X`| 31.9 mm |
|`C`| 53.2 mm |
|`S`| 106.2 mm |

Note that the K letter currently corresponds in fact to Ka band. 

### Available hydrometeor types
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

# Major updates
## June 2025
OPERADAR software now includes an executable to generate the lookup tables. The scattering coefficients stored in the tables are computed both in the Rayleigh approximation and using the T-matrix method (see [Mishchenko and Travis 1994](https://www.sciencedirect.com/science/article/pii/0030401894907315?via%3Dihub)).

## April 2025
OPERADAR software now handles Meso-NH model files
