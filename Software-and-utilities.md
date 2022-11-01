
# Requested by biology

## Installed

- [x] bc http://ftp.gnu.org/gnu/bc 
- [x] cmake https://github.com/Kitware/CMake 
- [x] curl https://curl.haxx.se 
- [x] gawk https://ftp.gnu.org/gnu/gawk 
- [x] go https://go.dev 
- [x] openssl https://github.com/openssl/openssl 
- [x] parallel ftp://ftp.gnu.org/gnu/parallel 


## To be installed

- [ ] boost https://dl.bintray.com/boostorg 
- [ ] gdal http://download.osgeo.org/gdal 
- [ ] geos http://download.osgeo.org/geos 
- [ ] gsl https://mirror.ibcp.fr/pub/gnu/gsl 
- [ ] libxml2 https://download.gnome.org/sources/libxml2 
- [ ] netcdf-c https://github.com/Unidata/netcdf-c 
- [ ] ninja https://github.com/ninja-build/ninja 
- [ ] pigz https://zlib.net/pigz 
- [ ] proj http://download.osgeo.org/proj 
- [ ] sqlite https://github.com/sqlite/sqlite 
- [ ] tcltk https://www.tcl.tk/ 
- [ ] udunits https://github.com/Unidata/UDUNITS-2 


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