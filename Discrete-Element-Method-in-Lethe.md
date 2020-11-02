Launching a DEM simulation in Lethe requires an executable of the required solver, and a parameters file (with extension .prm if it uses the parameter file format, or .json if it uses the JSON file format). The parameter file controls all aspect of the simulations. This section aims at describing the various parameters available within Lethe/DEM. The readers are recommended to visit [here](https://github.com/lethe-cfd/lethe/wiki/Understanding-the-Parameter-file) before reading the following.
# Parameters file (.prm)
The parameter file is composed of different subsections. In the following, the principal subsections of a DEM parameter template file are explained.

In the parameter file format, the parameters are established one by one using the following syntax example: 'set time end = 10' would fix the _end time_ to 10. The arguments can be either doubles, integers, strings or a choice between a predefined number of variable. In the parameter files, comments are preceded by the sharp symbol (e.g. '#comment').

## Simulation Control

This subsection contains the general information of the simulation, including time-step, end time, output path, log and output frequency. It is the most commonly modified section for a simulation. It should be mentioned that if the output path is specified in the parameter handler file, a folder with the specified name should be created before starting simulation in the working directory.

<pre><code>subsection Simulation Control
  # DEM time-step 
  set time step                 			 = 1e-5

  # Simulation end time.
  set time end       					 = 0.2

  # File output prefix
  set output path                                        = ./

  # Log frequency
  set log frequency				         = 1000

  # Output frequency
  set output frequency     = 1
end
</code></pre>

