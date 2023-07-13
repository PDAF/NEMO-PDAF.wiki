This page describes the implementation of the NEMO-PDAF offline mode.

## The code

The NEMO-PDAF offline mode is coded in the routines in `/offline_NEMO-PDAF`. The code is in wide parts identical to that of the online mode (the Makefile shows which codes are identical) but with an adapted driver for the offline model (the routines including `_offline` in their name). For the files which are identical, just copies of the code from the online mode are used. We will refine the compile process at a later stage to avoid duplicates.

The Makefile uses the compilation spefications from PDAF. It is assumed that the PDAF code package is located at `../../PDAF` relative to the code package. If this is not the case, the location can be adapted in the line<br>
`BASEDIR = ../../PDAF`

When one has tested that the PDAF library compiles successfully, one should be able to compile the NEMO-PDAF offline with by simply executing `make` (and perhaps specifying `PDAF_ARCH`). This generates the program `PDAF_offline`. 

**Requirements:**<br>
If you intent to run the offline code with MPI parallelization, a parallel NetCDF library is necessary. Apart from this the requirements are the same of for PDAF itself (thus, MPI and a scientific library providing BLAS and LAPACK).

## Running the code

To run the code one needs the namelist files `pdaf_offline.nml` and `namelist_cfg.pdaf`. The latter file is generally same same as fo rthe online mode. Below we describe the options that are parciular for the offline mode.

### Options in pdaf_offline.nml

The file `pdaf_offline.nml` is include setting which are particular for the offline implementation of the analysis step.

File specifications
 * **path_dims** string - Directory where the file holding the grid information is stored
 * **file_dims** string - Name of the NEMO output file holding the grid information
 * **coupling_nemo** string - 'ieoi': write a single increment file for the ensemble mean (ensemble OI mode); 'iens': write an ensemble of increment files

Further specifications
 * **use_wet_state** integer - Specify compression of state vector: (0) no compression; (1) use only full vertical mesh columns when surface gird point is wet; (2) compress to store only wet grid points in the state vector (default=0)
 * **jptra** integer - number of biogeochemical tracers included in the state vector (default=0; needs compilation with -Dkey_top)
 * **varname** string - name of the model field in `file_dims` that is used to define the land mask (default='thetao')
 * **ndastp** integer - specification of the date of the analysis in the format YYYYMMDD
 * **incrTime** real - specification of the date of the analysis in the format YYYMMDD.FF, where FF is the fraction of the day.
 * **read_decomp** logical - whether to read the domain decomposition for parallel execution from the decomposition file
 * **file_decomp** string - name of the file holding the domain decomposition information. (For the file format see initialize_offline.F90)


## Options in namelist_cfg.pdaf

This namelist file is used for the online and offline coupled implementations of NEMO-PDAF and when generating a covariance matrix.

Relevant variables from this file are in the namelists `ensemble_nml`, `state_vector` and `sfields_nml`. These namelist are described in the documentation of the file (see [https://github.com/PDAF/NEMO-PDAF/wiki/Options-for-NEMO%E2%80%90PDAF namelist_cfg.pdaf].

Important for the NEMO-PDAF offline mode is the following: The program cannot take the information about model fields from NEMO. Thus, one has to specify `sfields(i)%variable`, `sfields(i)%file`, and `sfields(i)%file_state` for all variables in the state vector.

