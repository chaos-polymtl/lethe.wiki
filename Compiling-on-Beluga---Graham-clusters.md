For compiling Lethe on Beluga or Graham clusters, `Trilinos` and `P4est` modules should be loaded. Note that all these operations can be performed on login nodes. `Trilinos12.12.1` can be loaded using:

           module load trilinos/12.12.1

Before loading `P4est`, we need to load the prerequisite modules:

           module load nixpkgs/16.09
           module load gcc/7.3.0
           module load openmpi/3.1.2

Loading `P4est2.0`:

           module load p4est/2.0

Then, we can clone and compile `dealii`. For cloning the master branch from `dealii` github repository:

           git clone https://github.com/dealii/dealii.git

Compiling `dealii` in the build folder, by defining path to installation folders of `Trilinos` and `P4est`:

           cmake ../dealii -DDEAL_II_WITH_MPI=ON -DDEAL_II_WITH_TRILINOS=ON -DTRILINOS_DIR=/cvmfs/soft.computecanada.ca/easybuild/software/2017/avx512/MPI/gcc7.3/openmpi3.1/trilinos/12.12.1/ -DDEAL_II_WITH_P4EST=ON -DP4EST_DIR=/cvmfs/soft.computecanada.ca/easybuild/software/2017/avx512/MPI/gcc7.3/openmpi3.1/p4est/2.0 -DCMAKE_INSTALL_PREFIX=/path/to/desired/installation