# How to run MITgcm-PDAF
Here I write down how to use PDAF in _tutorial_global_oce_latlon_ in MITgcm.
PDAF is already tested in _tutorial_barotropic_gyre_ in MITgcm as explained in `PDAF/PDAF_V2.0/modelbindings/MITgcm/README`, but under the simplified setting. My goal is to make PDAF working in more realistic setting which includes
* Read the initial condition from the ensemble
* Write the pickup files for each ensemble members for the restart
* Read observations files

## Prerequisite:
* [MITgcm](https://mitgcm.org): checkpoint68i 
* [PDAF](https://pdaf.awi.de): version 2.0
* Fortran compiler: we tested the code with _ifort version 19.1.3.304_ 

## Compiling PDAF
The followings are based on the local computing environment. You should adjust them according to yours.
(Please refer to [PDAF webpage for compiling PDAF](https://pdaf.awi.de/trac/wiki/FirstSteps)).

First, load the fortran compiler and related computing environment.
```
module load intel19/compiler-19
module load intel19/openmpi-3.1.6
module load intel19/netcdf-4.6.1
export NETCDF_ROOT="/usr/local/netcdf/461_intel19/"
export MPI_INC_DIR="/usr/local/mpi/intel19/openmpi-3.1.6/include/"
```
Then, 
1. copy `[PDAF_dir]/make.arch/linux_ifort.h` to `[PDAF_dir]/make.arch/linux_ifort_openmpi.h`.
2. in `make.arch/linux_ifort_openmpi.h`:
 - line 16: FC = mpif90
 - line 41: -openmp -> -qopenmp
 - line 52: MPI_INC = -I/usr/local/mpi/intel19/openmpi-3.1.6/include
 - line 58 and 59:
    NC_LIB   = -L/usr/local/netcdf/4.6.1_intel19/lib -lnetcdf
    NC_INC   = -I/usr/local/netcdf/4.6.1_intel19/include
3. compile the source code:
 - `cd [PDAF_dir]/PDAF_V2.0/src`
 - `make PDAF_ARCH=linux_ifort_openmpi`

If successful, you can see `[PDAF_dir]/lib/libpdaf-d.a`.

## Modification to MITgcm.
You can use the current repository for the following steps.
1. optimization file: as listed in `[PDAF_dir]/modelbindings/MITgcm/README`, you need to edit your optimization file at least three parts.
 - `DEFINES='-DWORDLENGTH=4'` -> `DEFINES='-DWORDLENGTH=4 -DUSE_PDAF'`
 - add `INCLUDES="$INCLUDES -I/home/hajsong/PDAF/PDAF_V2.0/include"`
 - add `LIBS="$LIBS -L/home/hajsong/PDAF/PDAF_V2.0/lib -lpdaf-d -mkl"`
2. `mkdir build_pdaf` and `cd build_pdaf`
3. `[MITgcm_dir]/tools/genmake2 -mods=../code_pdaf_v2 -of=[your_modified_optfile] -rootdir=[MITgcm_dir] -mpi`
4. `make depend`
  *_You may ignore the following warning messages_
```
WARNING: f90mkdepend: no source file found for module mpi
WARNING: f90mkdepend: no source file found for module mpi
WARNING: f90mkdepend: no source file found for module mpi
WARNING: f90mkdepend: no source file found for module mpi
WARNING: f90mkdepend: no source file found for module mpi
WARNING: f90mkdepend: no source file found for module mpi
WARNING: f90mkdepend: no source file found for module this
WARNING: f90mkdepend: no source file found for module this
WARNING: f90mkdepend: no source file found for module this
```
5. `make`


 
I assume that you can run the example case provided in the PDAF source code. 

1. We make a copy of the verification _tutorial_global_oce_latlon_ in your working space: 
```
cd [your_working_space] 
cp -r [MITgcm_directory]/verification/tutorial_global_oce_latlon .
cd tutorial_global_oce_latlon
``` 
2. `cp -r code code_pdaf`
3. `cd code_pdaf`
4. `cp [PDAF_V2.0_directory]/modelbindings/MITgcm/MITgcm-PDAF_binding_parallel/* .`
5. 


WARNING: f90mkdepend: no source file found for module mpi
WARNING: f90mkdepend: no source file found for module mpi
WARNING: f90mkdepend: no source file found for module mpi
WARNING: f90mkdepend: no source file found for module mpi
WARNING: f90mkdepend: no source file found for module mpi
WARNING: f90mkdepend: no source file found for module mpi
WARNING: f90mkdepend: no source file found for module this
WARNING: f90mkdepend: no source file found for module this
WARNING: f90mkdepend: no source file found for module this



## Build
* Please refer to [PDAF webpage for compiling PDAF](https://pdaf.awi.de/trac/wiki/FirstSteps).
* MITgcm
  * Compiling the model binding example for serial MITgcm without domain decomposition
