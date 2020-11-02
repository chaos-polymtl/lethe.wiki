Launching a DEM simulation in Lethe requires an executable of the required solver, and a parameters file (with extension .prm if it uses the parameter file format, or .json if it uses the JSON file format). The parameter file controls all aspect of the simulations. This section aims at describing the various parameters available within Lethe/DEM. The readers are recommended to visit [here](https://github.com/lethe-cfd/lethe/wiki/Understanding-the-Parameter-file) before reading the following.
# Parameters file (.prm)
The parameter file is composed of different subsections. In the following, the principal subsections of a DEM parameter template file are explained.

In the parameter file format, the parameters are established one by one using the following syntax example: 'set time end = 10' would fix the _end time_ to 10. The arguments can be either doubles, integers, strings or a choice between a predefined number of variable. In the parameter files, comments are preceded by the sharp symbol (e.g. '#comment').

## Simulation Control

This subsection contains the general information of the simulation, including _time-step_, _end time_, _output path_, _log_ and _output frequency_. It is the most commonly modified section for a simulation. It should be mentioned that if the _output path_ is specified in the parameter handler file, a folder with the specified name should be created before starting simulation in the working directory.

<pre><code>subsection simulation control
  # DEM time-step 
  set time step                 			 = 1e-5

  # Simulation end time
  set time end       					 = 0.2

  # File output prefix
  set output path                                        = ./

  # Log frequency
  set log frequency				         = 1000

  # Output frequency
  set output frequency            			 = 10000
end
</code></pre>

## Timer
This subsection deals with simulation timing information. If it is set to _end_, the simulation timing information will be printed at the end of simulation.

<pre><code>subsection timer
  set type    					         = end
</code></pre>

## Test
This subsection deals with simulation testing. If it is set to _true_, the information of all particles will be printed in _xyz_ format at the end of simulation in order (with particle id). Then these information can be compared with predefined values to ensure reproducibility of the simulations.

<pre><code>subsection test
  # DEM test
  # Choices are true|false
  set type    					         = false
</code></pre>

## Model Parameters
In this subsection, DEM simulation parameters are defined. These parameters include _contact detection method_ and its subsequent information (_dynamic contact search size coefficient_ **or** _contact detection frequency_ for _dynamic_ **or** _constant_ contact detection method), _repartition frequency_ for load balancing frequency (in parallel mode), _neighborhood threshold_ (which defines the contact neighbor list size: _neighborhood threshold_ * particle diameter), _particle particle contact force method_, _particle wall contact force method_ and _integration method_.

<pre><code>subsection model parameters
  # Contact detection method
  # Choices are constant|dynamic
  set contact detection method   			 = dynamic

  # Depending on the contact detection method, contact search size coefficient (safety factor multiplier for dynamic contact search) or contact detection frequency should be defined for dynamic and constant contact search methods, respectively.
  set dynamic contact search size coefficient	 	 = 0.9
  set contact detection frequency                 	 = 20

  # Load balancing repartition frequency
  set repartition frequency                              = 1050000

  # Particle-particle contact neighborhood size
  set neighborhood threshold				 = 1.6

  # Particle-particle contact force model
  # Choices are pp_linear|pp_nonlinear
  set particle particle contact force method             = pp_nonlinear

  # Particle-wall contact force model
  # Choices are pw_linear|pw_nonlinear
  set particle wall contact force method                 = pw_nonlinear

  # Integration method
  # Choices are euler|velocity_verlet
  set integration method				 = velocity_verlet
</code></pre>

