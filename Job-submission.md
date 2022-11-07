## General documentation

Slurm documentation : [web site](https://slurm.schedmd.com/documentation.html)

## Status of slurm

Get the status of the machines and the slurm partitions:

```shell
sinfo
```
A shorter version of with formatted output (alias)

```shell
si
```

## Submit jobs

You must create a slurm batch file to submit a job to a queue.
The directory `/software/doc/jobfiles` contains examples of batch files to submit different types of jobs such as job arrays, or mpi jobs, etc. You can copy one of these templates and adapt it to your problem to create the batch file.

One you have such a `batch` file you can submit it to slurm:

```shell
 sbatch batchfile
```

Submit an interactive job (-t 1-0 means 1 day maximum), bash means that we want to have a bash interactive shell:

```shell
 srun -N 1 --exclusive -t 1-0 --pty bash
```

Submit an interactive job (use all available memory):
```shell
 srun -N 1 --exclusive -t 1-0 --pty --mem=0 bash
```

## List jobs in the queues

The standard command is

```shell
 squeue
```
There is an alias with a more detailed version of the output

```shell
 sq
```

## Check job parameters

To show details of a job in the queue:
```shell
 scontrol show job <jobid>
```
where `<jobid>` is the job id (shown by `squeue`).

## Cancel a job

To cancel a job and remove it from the queue:
```shell
 scancel <jobid>
```
Note that you must be the owner of the job.
