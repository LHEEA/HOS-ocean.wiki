For developers/contributors to the HOS-ocean project, a GIT repository has been set-up. In order to avoid any issues concerning the main subroutines (representing the so-called High-Order Spectral method), benchmarking procedure of this main core is provided.

## General recommendations

It is asked for *anyone* contributing to HOS core, i.e. following routines
* `resol_HOS.f90`
* `variables_3D.f90`
* `filters.f90`
* `Makefile`: especially compilation options

to run the benchmark and ensure that results are not modified.

## Use of benchmark program

Benchmark program consists of two specific files with a corresponding Makefile
* `check_W_DYue.f90`
* `variables_3D_DYue.f90`
* `Makefile_test_W_DYue`

Linux/Unix environment: the compilation of the benchmark program is made with typical instructions
> make -Bf makefile_test_DYue

Windows environment: to be completed

## Run and results

The program is executed in command line.

TO BE COMPLETED

[![Analytics](https://ga-beacon.appspot.com/UA-70766250-3/your-repo/wiki-contribution?pixel)](https://github.com/igrigorik/ga-beacon)