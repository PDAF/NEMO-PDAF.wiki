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
 * **type_central_state** integer - Specify initialization of the initial central state of the ensemble: 0) use mean state of snapshots; 1) read central state from a NEMO output file; 2) Obtain central state from model task 1; thus using the state initialized by NEMO (=1 is usually used in the offline mode, while =2 is common in the online mode)
 * **ensscale** real - parameter to scale the ensemble spread. This can also be set separately for each model field in the state vector

## Namelist state_vector

This namelist allow to speficy which fields are included in the state vector
 * **screen** integer - control verbosity of the state vector setup
 * **n_fields_covar** integer - how many field to read from the covariance matrix. Assumed are that fields with indices 1 to n_fields_covar in the state vector are stored in the covariance matrix file (default=0 for reading all fields included in the state vector). 
 * **sv_temp** logical - whether to include temperature
 * **sv_salt** logical - whether to include salinity
 * **sv_ssh** logical - whether to include sea surface height
 * **sc_uvel** logical - whether to include zonal velocityght
 * **sv_vvel** logical - whether to include meridional velocity
 * **sv_trc** logical, dimension(jptra) - specify for each of the biogeochemical tracers whether it is included in the state vector (default sv_trc(:)=.false)

**Notes:** 
 * Usually it is useful to include all physics variables in the state vector because only fields included in the state vector are written into the state output file for the assimilation (`file_state`). Whether a field is actually updated by the assimilation can be specified separately in the namelist update_nml.
 * `update_trc` is only available if the program is compiled with the preprocessor flag (aka 'key' in NEMO) `key_top`. The value `jptra` is then taken from the model code


## Namelist update_nml

This namelist specifies which model fields are updated by the data assimilation. 
 * **update_temp** logical - whether to update the temperature field
 * **update_salt** logical - whether to update the salinity field
 * **update_ssh** logical - whether to update the sea surface height field
 * **update_vel** logical - whether to update the horizontal velocity fields
 * **update_trc** logical, dimension(jptra) - 
 
For the online-coupled code also the specification for NEMO's ASMINC module are included:
 * **do_asmiau** logical - True: use foreward incremental updating (IAU); False: use direct updating
 * **steps_asmiau** integer - number of time steps over which the IAU is performed
 * **shape_asmiau** integer - shape of the IAU weight function (0 for constant)

**Notes:** 
 * `update_trc` is only available if the program is compiled with the preprocessor flag (aka 'key' in NEMO) `key_top`. The value `jptra` is then taken from the model code

## Namelist sfields_nml

This namelist specifies the variables in the state vector. The information for the physics variables is coded with the default setting compatible with the ORCA2 case. The speficiations are for the array `sfields`. The dimension of this array is set form the number of physics variables plus the number of biogeochemical tracers included in the state vector. The properties have to be specified individually for each field included in the state vector. In the list `i` denotes the index of a field in the state vector
 * **sfields(i)%file** string - for `type_ens_init=0`: Specify the name of the input file from which snapshots are read; for `type_ens_init=2`: specify the name of the text file holding the list of snapshot files read to initialize the ensemble
 * **sfields(i)%file_state** string - for `type_central_state=0` (see `init_nml`): Specify the name of the input file from which the initial state estimate is read (usually only used in the offline mode)
 * **sfields(i)%variable** string - the name of the variable as specified in the NEMO file. The names are pre-defined with ORDA2 defaults. They only need to be specified if one deviates from these names. Also for the offline mode one needs to specify the variable names.
 * **sfields(i)%ensscale** real - ensemble scale factor (default=1.0); one might want to adapt this so that the ensemble sread represents the uncertainty

**Note:**
* If only physics variables are included in the state vector and if these have the default names, then only `sfields(:)%file` need to be specified
* If biogeochemical tracer are used the names of the variables are taken from NEMO. In this case also only the corresponding file names in `sfields(i)%file` (with i the indices of the tracer variables in the state vector) need to be specified

**Note for the offline mode:**
In case of the NEMO-PDAF offline mode, the program cannot take the information about model fields from NEMO. Thus, one has to specify
 * `sfields(i)%variable`, `sfields(i)%file`, and `sfields(i)%file_state`

## Namelists for observations

For each observation type there is a seprate namelist which is defined in the observation module of the particular observation type. 

Typical settings for the observations are (here demonstrated for the observation module `obs_sst_cmems_pdafomi.F90` (regional satellite observation of sea surface temperature for regular lat/lon grids)
 * **assim_sst_cmems** logical - whether to assimialte this observation type
 * **path_sst_cmems** string - directory holding the observation files
 * **file_sst_cmems** string - name of the observation file (the code assumes monthly files)
 * **varname_sst_cmems** string - name of the SST variable in the observation file
 * **mode_sst_cmems** integer - 0: linear interpolation onto observation grid; 1: super-obbing by averaging up to 4 neighboring observation around a grid point
 * **dist_sst_cmems** string - type of distance computation: 'geo' for geographic distance in km; 'gp' for grid point distance
 * **rms_obs_sst_cmems** real - observation error standard deviation (this could be replaced by observation error from the observation file if available, but this is not included in the code)
 * **lradius_sst_cmems** real - localization cut-off radius (in the unit according to `dist_sst_cmems`)
 * **sradius_sst_cmems** real - localization support radius (in the unit according to `dist_sst_cmems`; usually one sets this equal to sradius_sst_cmems)

The name of the options is specific for each observation type. Which options are available for a particular observation type might also vary. The declaration part in the code of an observation module will show what options are available.