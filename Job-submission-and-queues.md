## General documentation

Slurm documentation : [web site](https://slurm.schedmd.com/documentation.html)

Get the status of the machines and the slurm partitions:

```shell
 sinfo
```
Shorter version of sinfo with formated output (alias)

```shell
> si
```

Interroger l'état de slurm et des machines:


    sinfo



```shell
> si
> sq
```
Voici la commande pour changer l'état d'un nœud: 

    scontrol update nodename=node01 state=resume

Comme cela, il est aussi possible, par exemple, de mettre un nœud hors accès (pour la maintenance notamment) : 

    scontrol update NodeName=node[02-04] State=DRAIN Reason=”Maintenance”

Lancer un job interactif via slurm (-t 1-0 veut dire 1 jour max) :

    srun -N 1 --exclusive -t 1-0 --pty bash`

Lancer un job interactif via slurm (prend toute la mémoire disponible) :

    srun -N 1 --exclusive -t 1-0 --pty --mem=0 bash`

Vérifier les paramètres du job

    scontrol show job 215602`