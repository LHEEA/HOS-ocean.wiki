HOS-ocean has been developed for command-line run with an input file containing all specifications needed

All output files will be created in a directory `Results` that has to be created before the run by the user

## Input file

The input file has the following form and is assumed to be named `input_HOS.dat`

> Choice of computed case&ensp;&ensp;&ensp;&ensp;:: i_case&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 3    
> --- Geometry of the horizontal domain    
> Length in x-direction&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: xlen&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 80.0    
> Length in y-direction&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: ylen&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 20.0    
> --- Time stuff    
> Duration of the simulation&ensp;&ensp;&ensp;:: T_stop&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 5.0    
> Sampling frequency (output)&ensp;&ensp;:: f_out&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 5.0    
> Tolerance of RK scheme&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: toler            :: 1.0e-7    
> Dommermuth initialisation&ensp;&ensp;&ensp;&ensp;:: n&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 4    
> Dommermuth initialisation&ensp;&ensp;&ensp;&ensp;:: Ta&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 0.0    
> --- Physical dimensional parameters    
> Gravity&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: grav&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 9.81    
> Water depth&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: depth&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 35.    
> --- Irregular waves (i_case=3)    
> Peak period in s&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: Tp_real&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 10.0    
> Significant wave height in m :: Hs_real&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 4.5    
> JONSWAP Spectrum&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: gamma&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 3.3    
> Directionality (Dysthe)&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: beta&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 0.785398    
> --- Output files    
> Tecplot version&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: tecplot&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 11    
> Output: 1-dim. ; 0-nondim.&ensp;&ensp;&ensp;:: i_out_dim&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 1    
> 3d free surface quantities&ensp;&ensp;&ensp;:: i_3d&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 0    
> 3d modes&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: i_a_3d&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 1      
> 2d free surface, center line :: i_2d&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 0    
> Wave probes in domain&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: i_prob&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 0    
> Swense output 1='yes',0='no' :: i_sw&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;:: 1    

### Description of initial conditions

* i_case=1   : Starting from rest (useless for now)
* i_case=2   : Progressive natural mode which has to be specified by hand in `initial_condition.f90`
* i_case=21 : Standing natural mode which has to be specified by hand in `initial_condition.f90`
* i_case=3   : Irregular directional sea-state (linear) from spectrum defined as {{latex(S(\omega,\theta)=F(\omega).G(\theta))}}
    * {{latex(F(\omega))}} is a JONSWAP spectrum
    * {{latex(G(\theta))}} is a directional function defined as {{latex( G(\theta)=\frac{1}{\beta} ~ \cos^2\left(\frac{2\pi\theta}{4\beta} \right))}}
* i_case=31 : Irregular directional sea-state (linear) from spectrum file from WAVEWATCH III®
    * Filename to specify by hand in `initial_condition.f90`
    * Bilinear or bicubic interpolation to go from {{latex(S(f,\theta))}} to {{latex(S(k_x, k_y))}}
* i_case=32 : Irregular directional sea-state (linear) from previous HOS-ocean simulation
    * Temporal surface quantities are read from a file named `3d_ini.dat`
* i_case=8x : Nonlinear regular wave from stream function theory
    * x=[09,1,2,3,4]
    * ka=0.x ==> For instance i_case=82 means ka=0.2
    * Needs the presence of stream function coefficients in an external file named `waverf_L628_inf_ka0x_[...].cof`

### Geometry of the horizontal domain

* `xlen` and `ylen` are interpreted as integer and represent the number of wavelengths (i_case=8x) or peak wavelengths (i_case=3x) in the domain 

### Time stuff

* `T_stop` and `f_out` are defined with respect to the wave period (i_case=8x) or peak period (i_case=3x)
* `toler` gives the tolerance of the adaptative Runge-Kutta scheme
* `n` and `Ta` are the parameters of the relaxation at initial stages of computations (see Dommermuth, Wave Motion, 2000).

### Output files

Depending on the choices made in the input file (see above), different output files are created. They are created in a specific folder `Results` with a specific format dedicated to Tecplot visualization (version of Tecplot may be specified in `tecplot`).
The parameter `i_out_dim` specifies if output are dimensional(=1) or nondimensional(=0).

* `3d.dat` gives the 3D free surface quantities ({{latex(\eta)}} and {{latex(\phi^s)}}) as function of time
* `a_3d.dat` gives the modal amplitudes of free surface quantities ({{latex(\eta)}} and {{latex(\phi^s)}}) as function of time
* `2d.dat` gives the 2D free surface quantities ({{latex(\eta)}} and {{latex(\phi^s)}}) as function of time: i_2d=1
* `2dpt.dat` gives the 2D+t free surface elevation: i_2d=2
* `vol_energy.dat` gives the temporal evolution of volume and energy
* `modes_HOS_SWENSE.dat` gives the file containing modal information of volumic HOS field for visualization,physical interpretation of wavefield... or possible coupling between HOS and wave-structure interactions model for instance (SWENS method): see post-processing section
* `probes.dat` gives the free surface elevation at specific location given in file `prob.inp`: i_prob=1
* `phase_shift.dat` gives the phase shift between computed solution and reference Rienecker & Fenton solution: i_case=8x

## Post-processing

Typical post-processing will be provided in next future

### Description of kinematics inside fluid domain

`modes_HOS_SWENS.dat`

Velocity field, pressure field...

SWENS method...

Reference

### Analysis of wavefield

TO COME

Wave-by-wave analysis, statistics about the computed wavefield...

## Examples

Some input files examples will be provided