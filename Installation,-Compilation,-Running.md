**Required Installations: **
* [gfortran compiler](https://gcc.gnu.org/wiki/GFortranGettingStarted) for linux
* Installation of [OpenCoarrays](https://github.com/sourceryinstitute/OpenCoarrays/blob/master/INSTALL.md#linux)

Once the above are installed compilation is possible. 

**Compilation:**
1. find the OpenCoarray compiler executable directory. 
For example: `/HOME/open-coarrays-2.8.0/prerequisites/builds/opencoarrays/2.7.1/bin`
In this directory you will find: `caf` and `cafrun`

2. Compile: c`af acorr_coarray.f90 -o acorr.o`

**Running**
To run simply use it as you would an MPI executable but using cafrun. For example: 
`cafrun -np 10 acorr.o`


For example, if you are familiar with OpenMPI to compile:

`mpif90 program.f95 -o program`

And to run:

`mpirun -n 10 program`