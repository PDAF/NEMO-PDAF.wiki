In the NEMO-PDAF code one can either use model snapshots or a covariance matrix file to initialize the ensemble. The use of the covairance matrix is described in general on the PDAF website at https://pdaf.awi.de/trac/wiki/EnsembleGeneration.

Using a covariance matrix has the advantage that the major uncertainties are already represented in a relatively small ensemble.

## Generating the covariance matrix file 

The code for generating a covariance matrix is located in `TOOLS/generate_covar/`. 

The implementation follows the usual offline mode of PDAF, but here PDAF itself is not initialized. Several of the routines used in the program are identical to the online inplementation of PDAF with NEMO. The difference to the online code is that here the grid infromation cannot be obtained from NEMO modules but needs to be read from a file. Thus the use-includes from NEMO are deactivated and the variables are defined in the code itself. When running the program, the model grid infromation is read from a NEMO output file. This is then used for the state vector, which is defined analogous to the online assimilation code.

The program only works with a single MPI process, because the singular value decomposition computed inside the code is not parallelized.  

### Compiling

The compilation directly uses the compile definitions of PDAF. For this, one seed to set `BASEDIR` in the `Makefile` to the root directory of the PDAF installation. When this is done one can directly compile executing `make`.

### Configuration and running

The program needs the namelist files `pdaf_eofcovar.nml`, `pdaf_offline.nml` present in the directory as well as `namelist_cfg.pdaf` from the online-coupled assimilation code. 

Here `pdaf_offline.nml` includes in the namelist `pdaf_offline` the specification for the file used to read the model grid information. Further the possible compression of the state vector to wet grid points and the number of biogeochemical tracers can be specified (The number of biogeochemical tracers is only used if the program is compiled using the preprocessor flag '-Dkey_top').

The file `pdaf_eofcovar.nml` includes the settings for the generation oft he covariance matrix. One specifies the type of the snapshot reading (single file with namy snapshots or many files with one snapshot each), the location of the input files and the name of ouptut directory of the covariance matrix file. Further one specifies the window size of the running mean in case that a running mean is subtracted. 

The information read from `namelist_cfg.nml` is the namelist `ensemble_nml`. Here the value of `dim_ens` sets the number of snapshots that is read. 

A list of relevant options is given at the end of this page. An example for all three files is available in /examples/ORCA2_PISCES. 

Having configured the namelists one can run the program. This can be done interactively, e.g. on a workstation or in a batch job. 

The program writes a NetCDF file holding the singular values (EOFs) and singular values. The EOFs are stored like model fields. Thus they can easily be plotted to visualize the spatially varying patterns of the EOFs.

**Note**: Dependent on the model setup the memory required by the program can be rather high. E.g. for the rather coarse example of ORCA2_PISCES using dim_ens=60 and the 5 fields from the NEMO physics and a runnign mean, the routine for the covariance generation allocates about 3.2 GB of memory.

## Using the covariance matrix 

To use the coariance matrix to initialize the ensemble for data assimilation, one has to specify the file `file_covar` in `namelist_cfg.pdaf` and one has to set `type_ens_init = 3`. In this case, the ensemble is directly sampled from the covariance matrix information. 

## Options in pdaf_eofcovar.nml

File specifications
 * **path_ens** string - directory where snapshot files are stored
 * **file_covar** string - name of covariance matrix file
 * **path_covar** string - directory to which covariance matrix file is written

Specifications for computing the covariance matrix
 * **do_mv** integer - (0) no multivariate normalization; (1) apply multivariate normalization for each model field (default=0)
 * **hwindow** integer - half window size for computing a running mean (used with `running_mean`, default=5)
 * **limit** real - lower limit for singular values (default=1.0e-10)
 * **running_mean** integer - (0) do not use running mean; (1) subtract running mean with half window size `hwindow` from model snapshots (default=1)
 * **subtract_mean** integer - (1) let PDAF_eofcovar subtract the long time mean of the snapshots; (0) do not subtract the long-time mean. (default=0 and fixed to =0 for running_mean=1)
 * **type_ens_init** integer - How are snapshots read: (0) single file; (2) multiple files with 1 snapshot each (default=0)

## Options in pdaf_offline.nml

The file `pdaf_offline.nml` is used for generating the covariance matrix and likewise for the offline analysis step.

File specifications
 * **path_dims** string - Directory where the file holding the grid information is stored
 * **file_dims** string - Name of the NEMO output file holding the grid information

Further specifications
 * **use_wet_state** integer - Specify compression of state vector: (0) no compression; (1) use only full vertical mesh columns when surface gird point is wet; (2) compress to store only wet grid points in the state vector (default=0)
 * **jptra** integer - number of biogeochemical tracers included in the state vector (default=0; needs compilation with -Dkey_top)
 * **varname** string - name of the model field in `file_dims` that is used to define the land mask

## Options in namelist_cfg.pdaf

This namelist file is used for the online and offline coupled implementations of NEMO-PDAF and when generating a covariance matrix.

Relevant variables from this file are in the namelist `ensemble_nml`, `state_vector` and `sfields_nml`. These namelist are described in the documentation of the file `namelist_cfg.pdaf`.

Specific for the generation of covariance matrices:
 * **dim_ens** integer - This is in the namelist `ensemble_nml`. For the generation of the covariance matrix this specifies the number of snapshots that are read. The number of EOFs (singular values) specifying the covariance matrix that will be writting into the covariance matrix file will be dim_ens-1.