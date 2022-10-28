## Architecture of the cluster

The cluster is currently composed of the following nodes, numbered from node01 to node12.

- `master` node : which runs the queue system (SLURM) and home server
- `server` node : an old disk server used to store temporary files
- `node01-02` : 2x32 CPUs + 1 Tb RAM
- `node03-10` : 2x32 CPUs each + 256 Gb RAM
- `node11` : 2x22 CPUs + 4 GPUs + 384 Gb RAM
- `node12` : 2x64 CPUs + 1 Tb RAM

Nodes 1 to 11 must be used via the job scheduler (SLURM). 

Node 12 can be used for interactive job.

## Home directories

The user directories are accessible from all nodes:

- Home directory: `/cluster/raid/home`
- Production or backup directory: `/cluster/raid/data`

In addition, there is on each node a directory that can be used for local temporary files:

- Temp local directory: `/scratch`



