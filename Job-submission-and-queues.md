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

Submit an interactive job (-t 1-0 means 1 day maximum):

```shell
 srun -N 1 --exclusive -t 1-0 --pty bash
```

Submit an interactive job (use all avaiable memory):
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

```shell
    scontrol show job 215602
```