# Using SLURM

When sharing a cluster between several people, the risk of running jobs concurrently on the same
node is high. As soon as multiple processes share the same CPU Core we lose performance
because the CPU has to switch forth and back between the multiple processes. It is therefore much
faster to run one process after the other.

A job scheduling system takes care of that. It knows all the nodes and the available resources on
the nodes and it keeps a list of pending jobs and their requirements. As soon as enough node
resources (mainly CPU cores and memory) become available to launch one of the pending jobs the
scheduler assigns the necessary nodes and their resources to the job and starts it.
This system has another benefit: The user does not need to babysit his jobs. A user can simply
schedule a bunch of jobs and the scheduler will make sure, that the jobs are run as soon and as
efficiently as possible. So new jobs can be started overnight and during the weekend while nobody
is working so that the users can collect their results on the next day in the office.

On galileo, the job are scheduled using SLURM. You can find the full documentation on this [web site](https://slurm.schedmd.com/documentation.html).

# Main commands

## Status of slurm

Get an overview of the available nodes and the status of the machines and the slurm partitions:

```shell
sinfo
```
A shorter version with formatted output (alias)

```shell
si
```
This command will show the computing nodes and the partitions. Partitions
are like groups of nodes with a common property or a common setting in the job scheduler. A node
can be a member of several partitions. We often use partitions to group nodes with the same
hardware in a common group or to separate different generations of hardware in the same cluster.
But partitons can also be used to assign different priorities to jobs in those partitions, so that jobs in
a high-priority partition will be run before the jobs of a low-priority partition. The partition with a *
behind its name is the default partition.


## List jobs in the queues

The slurm command to query the queue status is called squeue.

```shell
 squeue
```
There is an alias with a more detailed version of the output

```shell
 sq
```

## Submit jobs

You must create a slurm batch file to submit a job to a queue.
The directory `/software/doc/jobfiles` contains examples of batch files to submit different types of jobs such as job arrays, or mpi jobs, etc. You can copy one of these templates and adapt it to your problem to create the batch file.

One you have such a `batch` file you can submit it to slurm:

```shell
 sbatch batch file
```


## Submit interactive jobs

The HPC cluster is built to run batch job. This means that the program are normally executed completely without any user interaction. For debugging or testing purposes it can be however useful to run a job interactively so one can see if for instance, the environment of the job is as it is expected.

Submit an interactive job (-t 1-0 means 1 day maximum), bash means that we want to have a bash interactive shell:

```shell
 srun -N 1 --exclusive -t 1-0 --pty bash
```

Submit an interactive job (use all available memory):
```shell
 srun -N 1 --exclusive -t 1-0 --pty --mem=0 bash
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

## Launching a Jupyter notebook

To launch jupyter with slurm, it is necessary to connect via a double ssh tunnel using a port number (to define and unique to each user).

First of all, log in with a double ssh tunnel with your defined ``port_number`` :
``ssh -L port_number:localhost:port_number testuser@galileo.unine.ch``. 
Once it is done, submit a job with ``sbatch`` with the following batch file :
```
#!/bin/bash
# Author : Julien Straubhaar, 2022
#
# Example to open a jupyter notebook instance via SLURM on a node of the cluster
# ------------------------------------------------------------------------------
#
# Submit with: sbatch job.sh
# When the job is running:
#    - get the port number (<port_number>) for connection in the first line of
#      the output file jupyter-notebook.out
#    - connect to the master via a double SSH tunnel from your computer using
#      the port number (from the previous point):
#      ssh -L <port_number>:localhost:<port_number> <username>@galileo
#    - open the output file jupyter-notebook.out and ctrl-click on the url to
#      open it in a browser
#
# WARNING: when the the allocated time for the job is entirely consumed, the job
# will be killed!
#

#-----------------------------------------------------------------------------
#SBATCH --job-name=jupyter-notebook
#SBATCH --output=%x.out             # %x : job-name (${SLURM_JOB_NAME})
#SBATCH --time=2:00:00
#
# ... for example to use gpu...
#SBATCH --partition=gpu              # partition "gpu" (-> node11)
#SBATCH --gres=gpu:rtx2080Ti:1       # generic consumable resources: (gpu:<type>:number_of_gpu)
#-----------------------------------------------------------------------------

#Pick a predefined port
port = 9876

#Forward the picked port to the master
ssh -N -f -R $port:localhost:$port master

#Start the notebook
echo "Connection via port: ${port}"
jupyter notebook --no-browser --port $port

```

After that, the only thing to do is to submit this batch with ``sbatch`` and after to open the ``.out`` file. You will find inside the url of the jupyter session to copy-paste in your browser.