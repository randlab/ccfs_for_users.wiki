
Welcome to **galileo**, the linux cluster of the CCFS.

## Structure of the cluster

Galileo contains one master node and 12 computing nodes. 

The nodes are numbered from node01 to node12.
- node01-02 : 32 cpus each + 1 Tb RAM
- node03-10 : 32 cpus each + 256 Gb RAM
- node11 : 44 cpus + 4 GPUs + 384 Gb RAM
- node12 : 128 cpus + 1 Tb RAM

Nodes 1 to 11 have to be used via the job scheduler (SLURM). 

Node 12 can be used for interactive job.

## Home directories

The user directories are accessible from all nodes:

- Home directory: `/cluster/raid/home`
- Production or backup directory: `/cluster/raid/data`

In addition, there is on each node a directory that can be used for local temporary files:

- Temp local directory: `/scratch`



