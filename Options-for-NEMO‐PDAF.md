This page describes the options in the namelists contained in the file `namelist_cfg.pdaf`

## Namelist ensemble_nml

The namelist only includes two options
 * **dim_ens** integer - the ensemble size
 * **screen** integer - verbosity flag for the parallelziation: (0) no outputs; (1) write process overview for the parallelization

## Namelist pdaf_nml

This namelist contains the specifications for the analysis step. Possible choices are explained in more detail in /MY_SRC_pdaf/assimilate_pdaf.F90
 * **screen** integer - verbosity of PDAF; =1 is useful
 * **delt_obs** integer - the number of time steps in the ensemble forecast until the next observations are available
 * **filtertype** integer - type of filter used in the assimilation (default=7 for LESTKF)
 * **forget** real - value of the forgetting factor (default=1.0, i.e. no inflation; usually >0 and <=1)
 * **locweight** integer - type of localization (default=2 for smooth weighting of observations with 5th order polynomial)
 * **type_trans** integer - type of ensemble transformation (=0 for deterministic (default); 1 for random rotations)

## Namelist io_nml

This namelist contains specification for the IO:
 * **verbose_io** integer - specify the verbosity of the IO functions (default=0 for no output; 1 for some; 2 for more output)
 * **save_var** string - whether to write the ensemble estimated variance fields ('none', 'fcst', 'ana', or 'both')
 * **save_state** string - whether to write the mean state fields into a file ('none', 'fcst', 'ana', or 'both')
 * **file_covar** string - path and file name for covariance matrix file
 * **path_ens** string - directory in which the snapshot files are stored that can be used to generate the ensemble (for type_ens_init/=3)
 * **path_inistate** string - directory in which the file(s) are stored which hold the initial state estimate

## Namelist init_nml

This namelist specifies the ensemble initialization
 * **ens_restart** logical - whether to perform an ensemble restart (if True, the ensemble is restarted bby letting NEMO read the individual restart file when running NEMO in spearate directories; thus no operations are performed in the PDAF user code)
 * **type_ens_init** integer - Type of the ensemble initialization: 0) read snapshots from a single files holding multiple snapshots; 2) read snapshots from a list of files each containing one snapshot; 3) initialize ensemble from covariance matrix
 * **type_central_state** integer - Specify initialization of the initial central state of the ensemble: 0) use mean state of snapshots; 1) read central state from a NEMO output file; 2) Obtain central state from model task 1 of the ensemble; thus using the state initialized by NEMO
 * **ensscale** real - parameter to scale the ensemble spread. This can also be set separately for each model field in the state vector

## Namelist update_nml

This namelist specifies which model fields are updated by the data assimilation. 
 * **update_temp** logical - whether to update the temperature field
 * **update_salt** logical - whether to update the salinity field
 * **update_ssh** logical - whether to update the sea surface height field
 * **update_vel** logical - whether to update the horizontal velocity fields
 
For the online-coupled code also the specification for NEMO's ASMINC module are included:
 * **do_asmiau** logical - True: use foreward incremental updating (IAU); False: use direct updating
 * **steps_asmiau** integer - number of time steps over which the IAU is performed
 * **shape_asmiau** integer - shape of the IAU weight function (0 for constant)

## NAemlist state_vector
