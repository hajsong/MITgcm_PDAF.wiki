# How to run MITgcm-PDAF
Here I write down the implementation of PDAF to _tutorial_global_oce_latlon_ in MITgcm.

## Prerequisite:
* [MITgcm](https://mitgcm.org): checkpoint68i 
* [PDAF](https://pdaf.awi.de): version 2.0
* Fortran compiler: we tested the code with _ifort version 19.1.3.304_ 

## Modification to MITgcm.
PDAF can be easily included in MITgcm simulation as the most of necessary files are provided in the PDAF package.
In particular, you can refer to the **README** file in `PDAF/PDAF_V2.0/modelbindings/MITgcm` for the detailed explanation.
* We make a copy of the verification _tutorial_global_oce_latlon_ in your working space: 
```
cd [your_working_space] 
cp -r ~/MITgcm/verification/tutorial_global_oce_latlon .
```
* 

## Build
* Please refer to [PDAF webpage for compiling PDAF](https://pdaf.awi.de/trac/wiki/FirstSteps).
* MITgcm
  * Compiling the model binding example for serial MITgcm without domain decomposition
