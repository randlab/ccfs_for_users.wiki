If your galileo account has just been created, you will find here some information that will get you started.

__IMPORTANT__: Please change your password upon your first login using the command `passwd`

## Connection

To connect to galileo, use ssh:
- on Linux or MacOS, type in your command line: `ssh <your_username>@galileo.unine.ch` (substitute <username> with your login)
- on Windows, you need an application which allows creating ssh connections.

__TIP for first-time Linux users__: when typing your password on the cluster, you will not see any characters appear (or placeholders, such as `*`). It is expected and common for all Linux systems! Just type your password as usual and press Enter.

## File transfer 

To transfer files between the cluster and your local machine, we suggest:
- `sshfs` for Linux/MacOS,
- an application such as FileZilla for Windows.


## R

If you use R, consider using Rstudio which is available under the address: `http://galileo.unine.ch:8787/`. Use your CCFS (galileo) credentials to sign in. The backend is running on the `epyc-node`, and, consequenntly, Rstudio has access to your galileo home. Rstudio serves for interactive computing. Intensive jobs (multiple CPU over multiple hours) should be submitted via SLURM instead.

Happy computing,
Your galileo admin