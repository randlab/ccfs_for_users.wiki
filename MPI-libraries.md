There are different versions of the MPI libraries installed on the cluster.

To run or compile a code that needs MPI, the user must select which version to use.

This process is managed using the `spack` utility: https://spack.io/

To use spack, the user must first load the spack tool.
```shell
loadspack
```
It is then possible to list all the installed version of MPI using
```shell
lsspack
```

and then, load the version of MPI that the user needs
```shell
spack load mpiversion
```

Note that these commands must be included in the batch file from slurm to load properly MPI in batch.


