
# Modules
Galileo supports the use of environment modules. They facilitate the modification of the user environment by for example modifying environment variables.

## Utilisation 
To activate them, it is neccessary to enter the command ``loadmodules`` and also to add the path where are the modules at your environment to MODULEPATH.
Generally, the modules will be installed in the ``/cluster/software/bioinformatics/modulefiles`` or ``/cluster/software/hydrogeol/modulefiles``. The syntax to use is (for bioinformatic modules):
``MODULEPATH=/software/bioinformatic/modulefiles:$MODULEPATH``
You can add these commands in your ~/.bashrc file to simplify your life.


Modules can then be imported with ``module load modulename``.

Modules are deactived with ``module unload modulename``.

## Hydrogeol modules

The following modules are installed in the /software/hydrogeol/modulefiles folder:
 - modflow 6

# Anaconda environments

Anaconda is already installed on CCFS and can be imported by typing the following command : 

``loadconda``