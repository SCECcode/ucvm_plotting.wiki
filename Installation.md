## UCVM Plotting Installation
UCVM plotting requires to pre-conditions. First, it requires an installation of UCVM. Second, it requires a python2 installation. These are available on USC Discovery cluster.

The ucvm_plotting scripts are written in python2 and the conversion of these scripts to Python3 has not been done yet. They make use of libraries such as basemap which may not be supported, so significant modification to the scripts are needed.

UCVM_plotting Python2 scripts will use the ucvm c-language executables, using the UCVM C API.

## Overview of Installation
1. Install UCVM on system. This includes installation of Python3
1. Install Python2 on the system
1. Move to the UCVM binary directory and clone the ucvm_plotting repo
1. Build ucvm_plotting
1. activate 

## Adding Python2 to Python3 anaconda installation

1. create conda environment
* conda create -n Python2 python=2.7 scipy pip numpy matplotlib basemap basemap-data-hires

## Building ucvm_plotting
*    conda activate withPython2
*    cd $UCVM_INSTALL_PATH/conf
*    source ucvm_env.sh
*    cd $TEST_UCVM_TARGET
*    git clone https://github.com/SCECcode/ucvm_plotting.git
*    cd ucvm_plotting
*    ./run_depth.sh

1. To Change back to python3 environment - the plot
*    conda deactivate

1. test ucvm_plotting / get an allocation 
*    cd $TEST_UCVM_TARGET/ucvm_plotting/examples
*    salloc --ntasks=1 --time=02:00:00
*    conda activate withPython2
*    ./run-tests
*    conda deactivate

##  How to Export Image from ucvm_Plotting Docker image
<pre>
xhost + 127.0.0.1
docker run -e DISPLAY=host.docker.internal:0 --rm -it --mount type=bind,source="$(pwd)"/target,destination=/app/target mpihuisu/py2ucvm:1.2

wait for the bash prompt,

try:

xeyes

which view_png.py

to test,

cd /app/ucvm_plotting/examples/cross_section
./run_cvmh_cross_section_vs.sh

and 
view_png.py -f cvmh_cross_section_vs.png

these steps should work on you mac laptop.
</pre>
