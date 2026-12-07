# To Do
Microphysics options
- [ ] compute pristine ice concentration for AROME files
- [ ] full 2-moment options
- [ ] multiple pristine ice crystals options (from C. Barthe)

Model compatibility
- [] different MesoNH (versions, profile ou after diag) and AROME files types (DDH netcdf, AROME files from HARMONIE/ALARO ?)
- [] ICON-D2 ?
- [] WRF-Thompson ? (branch E. Busquets ?)

Geometry
- [ ] add the radar geometry option (with elevations and beam filtering with gaussian)
- [ ] add flight track with varying altitude (for RASTA)

Other
- [ ] put Tmatrix tables online so that every one can get them (linked with David et al 2025 ?)
- [ ] put one MesoNh and one AROME example test files
- [x] Add "How to cite this code"


# To do Cloe
- [ ] explicitly compute the concentration for 1 moment species
- [x] check radar band consistency if operdar used within a loop
- [x] add a way to reinject the compute dpol fields into the input file