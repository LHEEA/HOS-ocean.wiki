HOS-ocean has been developed for command-line run with an input file containing all specifications needed.

All output files will be created in a directory `Results` that has to be created before the run by the user.

For Visual Studio users, the file `input_HOS.dat` and the `.cof` file need to be placed on the same folder as the Visual Studio project.


## Important parameters (`n1`, `n2`, `M`, `p1` and `p2`)

At first, user has to set values of integers `n1`, `n2`, `M`, `p1` and `p2` in `variables_3D.f90`

* For a 2D simulation, 
	* Compile with `n2=1` `AND` `p2=1` to adjust the memory allocation to minimum
	
	* If partial dealiasing is used, compile with `p1` set to maximal required value (total dealiasing is obtained with `p1=M` but it can be reduced if `p1` is further set to a value below `M`

* For a 3D simulation, 
	* Compile with `n2\=1` `AND` `p2` set to required value
	
	* If partial dealiasing is used in x-direction, compile with `p1` set to maximal required value (total dealiasing is obtained with `p1=M` but it can be reduced if `p1` is further set to a value below `M`
	
	* If partial dealiasing is used in y-direction, compile with `p2` set to maximal required value (total dealiasing is obtained with `p2=M` but it can be reduced if `p2` is further set to a value below `M`


## Input file

The input file has the following form and is assumed to be named `input_HOS.dat`

    Choice of computed case      :: i_case           :: 3
    --- Geometry of the horizontal domain
    Length in x-direction        :: xlen             :: 80.0
    Length in y-direction        :: ylen             :: 20.0
    --- Time stuff
    Duration of the simulation   :: T_stop           :: 5.0
    Sampling frequency (output)  :: f_out            :: 5.0
    Tolerance of RK scheme       :: toler            :: 1.0e-7
    Dommermuth initialisation    :: n                :: 4
    Dommermuth initialisation    :: Ta               :: 0.0
    --- Physical dimensional parameters
    Gravity                      :: grav             :: 9.81
    Water depth                  :: depth            :: 35.
    --- Irregular waves (i_case=3)
    Peak period in s             :: Tp_real          :: 10.0
    Significant wave height in m :: Hs_real          :: 4.5
    JONSWAP Spectrum             :: gamma            :: 3.3
    Directionality (Dysthe)      :: beta             :: 0.785398
    --- Output files
    Tecplot version              :: tecplot          :: 11
    Output: 1-dim. ; 0-nondim.   :: i_out_dim        :: 1
    3d free surface quantities   :: i_3d             :: 0
    3d modes                     :: i_a_3d           :: 1  
    2d free surface, center line :: i_2d             :: 0
    Wave probes in domain        :: i_prob           :: 0
    Swense output 1='yes',0='no' :: i_sw             :: 0

### Description of initial conditions

* `i_case=1`   : Starting from rest (useless for now)
* `i_case=2`   : Progressive natural mode which has to be specified by hand in `initial_condition.f90`
* `i_case=21`  : Standing natural mode which has to be specified by hand in `initial_condition.f90`
* `i_case=3`   : Irregular directional sea-state (linear) from spectrum defined as S(&omega;,&theta;)=F(&omega;).G(&theta;)
    * F(&omega;) is a JONSWAP spectrum
    * G(&theta;) is a directional function defined as G(&theta;) = 1/&beta; cos²(2&pi;&theta;/(4&beta;))
* `i_case=31` : Irregular directional sea-state (linear) from spectrum file from WAVEWATCH III®
    * Filename to specify by hand in `initial_condition.f90`
    * Bilinear or bicubic interpolation to go from S(f,&theta;) to S(k<sub>x</sub>,k<sub>y</sub>)
* `i_case=32` : Irregular directional sea-state (linear) from previous HOS-ocean simulation
    * Temporal surface quantities are read from a file named `3d_ini.dat`
    * The file 3d_ini.dat should have the same structure as the classical output of the free surface information of HOS, namely 3d.dat. 
    * The only difference is that it should contain only one time-step (in addition to the classical header). For this time step, you should have two columns containing for this time step the free surface elevation and the free surface velocity potential. 
    * For exact description, see in the file initial_condition.f90 the subroutine initiate_irreg_i.

* `i_case=8x` : Nonlinear regular wave from stream function theory
    * `x=[09,1,2,3,4]`
    * `ka=0.x` => For instance `i_case=82` means `ka=0.2`
    * Needs the presence of stream function coefficients in an external file named `waverf_L628_inf_ka0x_[...].cof`

### Geometry of the horizontal domain

* `xlen` and `ylen` are interpreted as integer and represent the number of wavelengths (`i_case=8x`) or peak wavelengths (`i_case=3x`) in the domain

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

## Examples

An input file example is provided with the source code.

![Analytics](https://ga-beacon.appspot.com/UA-70766250-3/HOS-ocean/wiki-running?pixel)