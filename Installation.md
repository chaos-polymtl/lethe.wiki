# Installation

Lethe can be installed on Linux either on a dedicated machine or on a virtual machine.
Lethe has been tested on numerous distributions, including Ubuntu 18.04 LTS, Centos 7 and Manjaro.

The installation of Lethe consists in three major steps:
* Installation of dealii dependency (mpi, p4est and trilinos)
* Installation of dealii
* Installation of lethe

There are two methods to install the dependencies. They can be either installed manually or through candi. The candi.sh shell script can download, configure, build, and installs all the dependencies.Then dealii should be installed manually.

Lethe cannot be installed without p4est and Trilinos. Although Lethe can be run in serial and distributed (parallel) mode, it uses p4est and Trilinos for mesh decomposition and linear solvers respectively. Lethe generally supports the lastest release of the dealii library.

# 1. Installation of dealii dependencies

## MPI

MPI, for Message Passing Interface, is required for the installation of all components of Lethe. Therefore it should be the first thing you install. On most Linux based OS, MPI can be installed directly from your package manager. As an example, in Ubuntu:

`sudo apt-get install libopenmpi-dev openmpi-bin openmpi-common`

## numdiff

numdiff is used within the automatic testing procedure of Lethe to compare files obtained through floating point arithmetic. Without numdiff, Lethe automatic tests may fail when they should not. Numdiff can be installed directly from your package manager.

`sudo apt-get install numdiff`


## P4est

To install p4est, the usual installation procedure of dealii can be followed:

https://www.dealii.org/current/external-libs/p4est.html

## Trilinos

The installation of Trilinos should be done using the installation procedure of dealii:

https://www.dealii.org/current/external-libs/trilinos.html

## Candi
To install the dependencies (mpi, p4est and trilinos) all together by Candi, the following procedure can be followed:

https://github.com/dealii/candi.git

# 2. Installation of dealii


* Clone dealii from the official repository (https://github.com/dealii/dealii)

`$ git clone https://github.com/dealii/dealii `

* Configure dealii in a build folder at the same level as the source code

`$ mkdir build`

`$ cd build`

Depending on how you have installed p4est and Trilinos, you may need to specify the installation folder of the two libraries

`$ cmake ../dealii -DDEAL_II_WITH_MPI=ON -DDEAL_II_WITH_TRILINOS=ON -DTRILINOS_DIR=path/to/your/trilinos/installation  
    -DDEAL_II_WITH_P4EST=ON -DP4EST_DIR=path/to/your/p4est/installation -DCMAKE_INSTALL_PREFIX=/path/to/desired/installation`

* Compile dealii

`$ make -j<nprocessor> install`

* Create an environment variable for the DEALII directory. 

`$ export DEAL_II_DIR=/path/to/dealii/installation`

* It is generally recommended to add variable to your bashrc so it is always loaded:

`$ echo "export DEAL_II_DIR=/path/to/dealii/installation" >> ~/.bashrc`


# 3. Installation of lethe

* Clone lethe from the official repository (https://github.com/lethe-cfd/lethe)

* Create a build folder at the same level as the lethe folder

`mkdir build`

* Compile Lethe choosing the compilation option (Debug or Release)

`cmake ../lethe -DCMAKE_BUILD_TYPE=Debug`

or

`cmake ../lethe -DCMAKE_BUILD_TYPE=Release`

Compiling

`make -j<numprocs>`

# 4. Testing your installation

The validity of your installation can be tested by running Lethe test suite. Within the build folder, the test suite can be launched with the following command:

`ctest -j<numprocs>`



