## Beluga, Graham or Cedar
Compiling Lethe on Beluga, Graham or Cedar is relatively straightforward, especially since all of these cluster share a very similar environment. To compile Lethe, the `Trilinos`, `Parmetis` and `P4est` modules should be loaded. Note that all these operations can be performed on login nodes.

Before loading `Trilinos`, `Parmetis` and `P4est`, we need to load the prerequisite modules:

<pre><code>module load nixpkgs/16.09
module load gcc/7.3.0
module load openmpi/3.1.2
</code></pre>

`Trilinos12.12.1` can be loaded using:

<pre><code>module load trilinos/12.12.1</code></pre>

Loading `Parmetis4.0.3`:

<pre><code>module load parmetis/4.0.3</code></pre>

Loading `P4est2.0`:

<pre><code>module load p4est/2.0</code></pre>


Then, we can clone and compile `dealii`. To clone the master branch from `dealii` github repository:

<pre><code>git clone https://github.com/dealii/dealii.git</code></pre>

We can compile `dealii` in the build folder, by defining path to installation folders of `Trilinos`, `Parmetis` and `P4est`:

<pre><code>cmake ../dealii -DDEAL_II_WITH_MPI=ON -DDEAL_II_WITH_TRILINOS=ON -DTRILINOS_DIR=$EBROOTTRILINOS -DDEAL_II_WITH_P4EST=ON -DP4EST_DIR=$EBROOTP4EST -DDEAL_II_WITH_METIS=ON -DMETIS_DIR=$EBROOTPARMETIS -DCMAKE_INSTALL_PREFIX=/path/to/desired/installation</code></pre>

and :
<pre><code>make -j<nprocessor> install</code></pre>

Where <nprocessor> is the number of processors used for the compilation. On login nodes, a maximum of 8 cores should be used in order to ensure that other users can continue using the cluster without slowdowns.

:warning: if `make install` triggers an error, run the command `which trilinos`. If it returns `/usr/bin/which: no trilinos in`, try removing the deal.ii build folder, recreating it and specify explicitly libraries' paths on the `cmake`, with:
<pre><code>cmake ../dealii -DDEAL_II_WITH_MPI=ON -DDEAL_II_WITH_TRILINOS=ON -DTRILINOS_DIR=/cvmfs/soft.computecanada.ca/easybuild/software/2017/avx512/MPI/gcc7.3/openmpi3.1/trilinos/12.12.1/ -DDEAL_II_WITH_P4EST=ON -DP4EST_DIR=/cvmfs/soft.computecanada.ca/easybuild/software/2017/avx512/MPI/gcc7.3/openmpi3.1/p4est/2.0/ -DDEAL_II_WITH_METIS=ON -DMETIS_DIR=/cvmfs/soft.computecanada.ca/easybuild/software/2017/avx512/MPI/gcc7.3/openmpi3.1/parmetis/4.0.3/</code></pre>

Finally, we can download `Lethe` and compile it in Release mode using the `dealii` library:

<pre><code>git clone https://github.com/lethe-cfd/lethe.git</code></pre>

Create along a `build` directory for `Lethe`, and run in it:
<pre><code>
cmake -DDEAL_II_DIR=/path/to/dealii/installation/folder ../lethe
cmake ../lethe -DCMAKE_BUILD_TYPE=Release
make -j<nprocessor>
</code></pre>

