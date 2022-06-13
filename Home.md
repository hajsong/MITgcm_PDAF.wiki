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

## Modification to MITgcm.
Most of the changes you need to make, including the optimization file, are listed in `PDAF/PDAF_V2.0/modelbindings/MITgcm/README`.
I assume that you can run the example case provided in the PDAF source code. 
The following is the steps I make. Please note that some of the steps are replication of those in `PDAF/PDAF_V2.0/modelbindings/MITgcm/README`.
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
## Build
* Please refer to [PDAF webpage for compiling PDAF](https://pdaf.awi.de/trac/wiki/FirstSteps).
* MITgcm
  * Compiling the model binding example for serial MITgcm without domain decomposition
