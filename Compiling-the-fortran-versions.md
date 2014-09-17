Below, details of compiling the fortran versions of SFINCS on various computational systems are discussed.

For large problem sizes (i.e. high resolution), superlu_dist seems to work better than mumps.  (Mumps returns a range of strange error messages.)  Therefore it is recommended that you use superlu_dist rather than mumps by setting `whichParallelSolverToFactorPreconditioner = 2` in `input.namelist`.

Superlu_dist had a bug prior to version 3.3 which causes SFINCS to sometimes return NaN, or to require many more iterations of the Krylov solver than necessary.  Therefore be sure to use superlu_dist version no earlier than 3.3.  On Cray computational systems, superlu_dist is included in a "cray-tpsl" module, and you can run `module help cray-tpsl` to check which version of superlu_dist is being used.

### NERSC Edison

The following procedure worked as of 22 Feb 2014.

First, enter the following commands from the `sfincs/fortran/singleSpecies/` and/or `sfincs/fortran/multiSpecies/` directories:

    cp makefile.edison makefile  
    module load cray-petsc  
    module load cray-hdf5-parallel
    make all

(Note that this procedure uses the default compiler, intel.)  During compiling I get this warning several times

    ifort: command line warning #10120: overriding '-xAVX' with '-msse3'

as well as this warning during linking:

    /opt/cray/hdf5-parallel/1.8.11/INTEL/130/lib/libhdf5_parallel.a(H5PL.o): In function `H5PL_load':
    H5PL.c:(.text+0x393): warning: Using 'dlopen' in statically linked applications requires at runtime the shared libraries from the glibc version used for linking

But SFINCS seems to run fine nonetheless.

### IPP Hydra cluster: hydra.rzg.mpg.de

The following procedure worked as of 17 Sep 2014.

First, enter the following (tcsh) commands from the `sfincs/fortran/singleSpecies/` and/or `sfincs/fortran/multiSpecies/` directories:

    module load petsc-real/3.5.1  
    module load hdf5-mpi  
    setenv SFINCS_SYSTEM hydra  
    make clean  
    make all  

To run one also needs to add `${HDF5_HOME}/lib` to `LD_LIBRARY_PATH`.
As an example to run interactively with 8 processes:

    ssh hydra-i.rzg.mpg.de  

Create a file named `host.list` with a line `localhost` (i.e. 8 lines in this example) for each processor you intend to use, in the simulation directory.
   
    module load petsc-real/3.5.1  
    module load hdf5-mpi  
    setenv LD_LIBRARY_PATH ${LD_LIBRARY_PATH}:${HDF5_HOME}/lib  
    poe ./sfincs -procs 8  
