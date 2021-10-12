## Installing deal.ii

All operations can be performed on login nodes. Before loading `Trilinos`, `Parmetis` and `P4est`, we need to load the prerequisite modules:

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
<pre><code>make -jX install</code></pre>

Where `X` is the number of processors used for the compilation. On login nodes, a maximum of 8 cores should be used in order to ensure that other users can continue using the cluster without slowdowns.

:warning: if `make install` triggers an error, run the command `which trilinos`. If it returns `/usr/bin/which: no trilinos in`, try removing the deal.ii build folder, recreating it and specify explicitly libraries' paths on the `cmake`.

## Compiling Lethe

After installing deal.ii, compiling `Lethe` on Beluga, Niagara, Graham or Cedar is relatively straightforward, especially since all of these cluster share a very similar environment. To compile Lethe, the `Trilinos`, `Parmetis` and `P4est` modules should be loaded. 

Download `Lethe` and compile it in Release mode using the `dealii` library:

<pre><code>git clone https://github.com/lethe-cfd/lethe.git</code></pre>

Create along a `build` directory for `Lethe`, and run in it:
<pre><code>cmake ../lethe -DDEAL_II_DIR=/path/to/dealii/installation/folder -DCMAKE_BUILD_TYPE=Release
make -jX
</code></pre>

To install `Lethe`, so that applications can be found easily in `installation-folder/bin`, use:

<pre><code>cmake ../lethe  -DDEAL_II_DIR=/path/to/dealii/installation/folder -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/path/to/desired/installation
make install -jX
</code></pre>

where `X` is the number of processors used (`X<=8` on login nodes).

## Copying local files

On Linux, use `scp` (for secure copy) to copy needed files for the simulation (`prm`, `msh`):
<pre><code>scp /home/path/in/your/computer/*.prm username@clustername.calculcanada.ca:/scratch/teamname/username/path/in/cluster
</code></pre>

NB: simulation files must be in `scratch`.

On Windows, use third-party, such as `PuTTY` (see the [wiki page on Transferring data](https://docs.computecanada.ca/wiki/Transferring_data)))

## Launching simulations

Simulations sent to the scheduler via batch scripts, visit Compute Canada wiki page more information about the [scheduler](https://docs.computecanada.ca/wiki/What_is_a_scheduler%3F) and [running jobs](https://docs.computecanada.ca/wiki/Running_jobs). For your convenience, an example of `job.sh` used on Niagara is given below:

<pre><code>#!/bin/bash
#SBATCH --account=$yourgroupaccount
#SBATCH --ntasks-per-node=$X #from 1 to 40 on Niagara
#SBATCH --nodes=1 #number of whode nodes used (each with up to 40 tasks-per-node)
#SBATCH --time=1:00:00 #maximum time for the simulation (hh:mm:ss)
#SBATCH --job-name=$yourjobname
#SBATCH --mail-type=BEGIN #email preferences
#SBATCH --mail-type=END
#SBATCH --mail-type=FAIL
#SBATCH --mail-user=$your.email.adress@email.provider

module load CCEnv
module load StdEnv/2020
module load gcc/9.3.0
module load openmpi/4.0.3
module load dealii/9.3.1

srun $HOME/lethe/inst/bin/$lethe_application_name_wanted $parameter_file_name.prm
</code></pre>

The job is sent using:
<pre><code>sbatch job.sh
</code></pre>

Status can be followed with the `sq` command: under `ST`, `PD` indicates a pending job, and `R` a running job.

Console outputs are written in `slurm-$jobID.out`. For instance, to display the `20` last lines from this file, use:
<pre><code>tail -n 20 slurm-$jobID.out
</code></pre>

## Annex: saving ssh key (Linux)

To save your key on the cluster, so that it is not asked at each log or file copy, generate your ssh-key with:

<pre><code>ssh-keygen
</code></pre>

and copy it on the cluster:

<pre><code>ssh-copy-id username@clustername.calculcanada.ca
</code></pre>