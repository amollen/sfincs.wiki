Below, details of compiling the fortran versions of SFINCS on various computational systems are discussed.

### NERSC Edison

The following procedure worked as of 20 Feb 2014.

    cp makefile.hopper makefile  
    module load cray-petsc  
    module load cray-hdf5-parallel

The default compiler, intel, seemed to work. Use superlu-dist rather than mumps.