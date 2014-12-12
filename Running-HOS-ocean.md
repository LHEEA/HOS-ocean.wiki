HOS-ocean has been developed for command-line run with an input file containing all specifications needed.

All output files will be created in a directory `Results` that has to be created before the run by the user.

## Important parameters (n1, n2, M, p1 and p2)

At first, user has to set values of integers n1, n2, M, p1 and p2 in `variables_3D.f90`

* For a 2D simulation, 
	* Compile with n2=1 AND p2=1 to adjust the memory allocation to minimum
	
	* If partial dealiasing is used, compile with p1 set to maximal required value (total dealiasing is obtained with p1=M but it can be reduced if p1 is further set to a value below M

* For a 3D simulation, 
	* Compile with n2\=1 AND p2 set to required value
	
	* If partial dealiasing is used in x-direction, compile with p1 set to maximal required value (total dealiasing is obtained with p1=M but it can be reduced if p1 is further set to a value below M
	
	* If partial dealiasing is used in y-direction, compile with p2 set to maximal required value (total dealiasing is obtained with p2=M but it can be reduced if p2 is further set to a value below M


## Input file

The input file has the following form and is assumed to be named `input_HOS.dat`

![input file](http://i.imgur.com/xsNJz6W.png?1)    

### Description of initial conditions

* i_case=1   : Starting from rest (useless for now)
* i_case=2   : Progressive natural mode which has to be specified by hand in `initial_condition.f90`
* i_case=21  : Standing natural mode which has to be specified by hand in `initial_condition.f90`
* i_case=3   : Irregular directional sea-state (linear) from spectrum defined as S(&omega;,&theta;)=F(&omega;).G(&theta;)
    * F(&omega;) is a JONSWAP spectrum
    * G(&theta;) is a directional function defined as G(&theta;) = 1/&beta; cos²(2&pi;&theta;/(4&beta;))
* i_case=31 : Irregular directional sea-state (linear) from spectrum file from WAVEWATCH III®
    * Filename to specify by hand in `initial_condition.f90`
    * Bilinear or bicubic interpolation to go from S(f,&theta;) to S(k<sub>x</sub>,k<sub>y</sub>)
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

* `3d.dat` gives the 3D free surface quantities (&eta; and &phi;<sup>s</sup>) as function of time
* `a_3d.dat` gives the modal amplitudes of free surface quantities (&eta; and &phi;<sup>s</sup>) as function of time
* `2d.dat` gives the 2D free surface quantities (&eta; and &phi;<sup>s</sup>) as function of time: i_2d=1
* `2dpt.dat` gives the 2D+t free surface elevation: i_2d=2
* `vol_energy.dat` gives the temporal evolution of volume and energy
* `modes_HOS_SWENSE.dat` gives the file containing modal information of volumic HOS field for visualization,physical interpretation of wavefield... or possible coupling between HOS and wave-structure interactions model for instance (SWENS method): see post-processing section
* `probes.dat` gives the free surface elevation at specific location given in file `prob.inp`: i_prob=1
* `phase_shift.dat` gives the phase shift between computed solution and reference Rienecker & Fenton solution: i_case=8x

## Post-processing

Typical post-processing will be provided in next future

### Description of kinematics inside fluid domain

`modes_HOS_SWENSE.dat`

Velocity field, pressure field...

SWENS method...

Reference

### Analysis of wavefield

TO COME

Wave-by-wave analysis, statistics about the computed wavefield...

## Examples

Some input files examples will be provided