Radioactive particle tracking (RPT) is a non-intrusive velocimetry method which is used to study the hydrodynamics of single and multiphase systems. Launching a RPT simulation for photon count calculation in Lethe requires a solver which is rpt_3d, a parameter file, two files including detector and particle positions inside the vessel. The particle positions file includes either the experimental calibration positions or a set of generated points inside the vessel by the user. Detector positions file contains the position of detector face canter and the position of a point inside the detector on its axis. In Lethe-RPT code the middle bottom of the cylinder is considered as the origin.  An example of these two files can be find (here, I will put the link from example) This section aims at describing the various parameters available within Lethe-RPT.
# Parameters file (.prm)
In the parameter file format, the parameters are established one by one using the following syntax for instance: 'set reactor radius= 0.1' would fix the reactor radius to 0.1 m. The arguments can be either doubles, integers, or a choice between a predefined condition. In the parameter files, comments are preceded by the sharp symbol (e.g., '#comment').

The parameter file is composed of different subsections. In the following, the principal subsections of a RPT parameter template file are explained.

 1. [RPT parameters](#RPT-parameters)
 1. [Parameter tuning](#Parameter-tuning)
 1. [Detector parameters](#Detector-parameters)

## RPT parameters

This subsection contains the general information for photon count calculation which is described in detail in this part.
“Particle position file” defines the file that Lethe uses to read the particle positions inside the vessel. Setting the option “export counts” to true allows exporting the results in a .csv file. The entry “counts file” specifies the mentioned .csv file name. The number of Monte-Carlo iteration (the number of traced gamma-ray from each particle position to the detector within the defined solid angle) is defined by “monte carlo iteration”. Setting “random number seed” to auto allows us to generate random numbers for the Monte-Carlo calculation. Reactor radius defines the radius of the cylindrical tank in which simulations are carried out. “Peak-to-total” ratio is the relation between the area of photopeak and the total area in the spectrum. The amount of time for which the RPT hardware records the photon count at each position is specified by “sampling time”. A sample of this subsection is shown below:

<pre><code>subsection rpt parameters
    set particle positions file          = positions1.particle
    set export counts                    = true
    set monte carlo iteration            = 1000000
    set random number seed               = auto
    set reactor radius       	         = 0.1
    set peak-to-total ratio  	         = 0.4
    set sampling time        	         = 1
end
</code></pre>

## Parameter tuning
This subsection contains information regarding the photon count calculation which has also been used in the detector’s parameter tunning process.  Setting “tuning” to false allows Lethe-RPT to calculates the photon counts at each particle position with respect to the detector. In order to tune the detector’s parameter this option musted be set to true.
“Gamma-rays emitted” indicates the number gamma-rays emitted by each disintegration. RPT technique works based on the attenuation of the light which travels from the tracer particle to the detector through the reactor. Therefore, the attenuation coefficient of the detector’s crystal and that of the materials inside the reactor must be specified. These parameters respectively are defined as “attenuation coefficient detector” and “attenuation coefficient reactor”. The “dead time” specifies detector dead time parameter and “activity” declares the radioactive source activity.

<pre><code>subsection Parameter tuning
 subsection parameter tuning
    set tuning                           = false	
    set dead time       		 = 1e-5
    set activity  			 = 2e6
    set gamma-rays emitted        	 = 2
    set attenuation coefficient reactor  = 10
    set attenuation coefficient detector = 21.477
end
</code></pre>

## Test
This subsection deals with simulation testing. If it is set to _true_, the sorted (using particle id) information of all particles will be printed in _xyz_ format at the end of simulation. Then these information can be compared with predefined values to ensure reproducibility of the simulations.

<pre><code>subsection test
  # DEM test
  # Choices are true|false
  set type    					         = false
end
</code></pre>

## Model Parameters
In this subsection, DEM simulation parameters are defined. These parameters include _contact detection method_ and its subsequent information (_dynamic contact search size coefficient_ **or** _contact detection frequency_ for _dynamic_ **or** _constant_ contact detection method), _repartition method_ (once, frequent or dynamic) for load balancing (in parallel mode), _neighborhood threshold_ (which defines the contact neighbor list size: _neighborhood threshold_ * particle diameter), _particle particle contact force method_, _particle wall contact force method_ and _integration method_. Choosing once _repartition method_, requires defining the step at which the code calls load balancing (_load balance step_). Dynamic _repartition method_ requires defining _load balance frequency_, and in dynamic _repartition method_, we should define _load balance threshold_ and _dynamic load balance check frequency_. In dynamic load balancing, the code checks the distribution of particles among the processors, every _dynamic load balance check frequency_ steps, and if its non-uniformity exceeds _load balance threshold_, it calls load-balancing.

<pre><code>subsection model parameters
  # Contact detection method
  # Choices are constant|dynamic
  set contact detection method   			 = dynamic

  # Depending on the contact detection method, contact search size coefficient (safety factor multiplier for dynamic contact search) or contact detection frequency should be defined for dynamic and constant contact search methods, respectively.
  set dynamic contact search size coefficient	 	 = 0.9
  set contact detection frequency                 	 = 20

  # Load balancing method and its subsequent information
  set load balance method				 = frequent
  set load balance frequency				 = 200000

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
end
</code></pre>

## Physical Properties
In this subsection, physical properties of the simulation are defined. These properties include gravitational acceleration (_gx_, _gy_ and _gz_), number of particle types, and for each type, particle _diameter_, particle _density_, _Young's modulus_ of particle and wall, _Poisson ratio_ of particle and wall, _restitution coefficient_ of particle and wall, _friction coefficient_ of particle and wall and _rolling friction coefficient_ of particle and wall.

<pre><code>subsection model parameters
  # Gravitational acceleration in x direction
  set gx            		 			 = 0.0

  # Gravitational acceleration in y direction
  set gy            		 			 = 0.0

  # Gravitational acceleration in z direction
  set gz            		 			 = -9.81

  # Number of particle types
  set number of particle types	                         = 1

  # Entering particle type 0
    	subsection particle type 0

  # Size distribution of particle type 0
		set size distribution type		= uniform

  # Particle diameter
                set diameter            	 	= 0.005

  # Number of particles in type 0
		set number				= 132300

  # Particle density
                set density            	 		= 2000

  # Young's modulus of particle
                set young modulus particle         	= 1000000

  # Poisson ratio of particle
                set poisson ratio particle            	= 0.3

  # Coefficient of restitution of particle
                set restitution coefficient particle    = 0.95

  # Coefficient of friction of particle
                set friction coefficient particle       = 0.05

  # Coefficient of rolling friction of particle
                set rolling friction particle           = 0.1
	end

  # Young's modulus of wall
  set young modulus wall            			 = 1000000

  # Poisson ratio of wall
  set poisson ratio wall            			 = 0.3

  # Coefficient of restitution of wall
  set restitution coefficient wall           		 = 0.95

  # Coefficient of friction of wall
  set friction coefficient wall         		 = 0.05

  # Coefficient of rolling friction of wall
  set rolling friction wall         	      	  	 = 0.1
end
</code></pre>

## Insertion Info
Particle insertion information are defined in this section. These information include _insertion method_, _inserted number of particles at each insertion step_, _insertion frequency_, dimensions of the insertion box, approximate initial distance between particles at insertion steps and information about randomness of initial positions of particles. If insertion method is _uniform_, the particles are uniformly (without randomness in initial location) inserted. On the other hand, in _non_uniform_ insertion, initial locations of particles in _x_ and _y_ directions are chosen randomly. Using _non_uniform_ insertion, insertion _random number range_ and _insertion random number seed_ are also required in the parameter handler file.

<pre><code>subsection insertion info
  # Insertion method
  # Choices are uniform|non_uniform
  set insertion method				        = non_uniform

  # Number of inserted particles at each insertion step. This value may change automatically if the insertion box is not adequately large to handle all the inserted particles
  set inserted number of particles at each time step    = 100

  # Insertion frequency
  set insertion frequency            		 	= 20000

  # Insertion box dimensions (xmin, xmax, ymin, ymax, zmin, zmax)
  set insertion box minimum x            	 	= -0.05
  set insertion box minimum y            	        = -0.05
  set insertion box minimum z            	        = -0.03
  set insertion box maximum x            	        = 0.05
  set insertion box maximum y           	 	= 0.05
  set insertion box maximum z            	        = 0.07

  # This value controls the distance between center of inserted particles (the distance is: [distance threshold] * [diameter of particles]). The distance is modified by a random number if non_uniform insertion is chosen
  set insertion distance threshold			= 2

  # Random number range and seed for non_uniform insertion
  set insertion random number range			= 0.75
  set insertion random number seed			= 19
end
</code></pre>

## Floating Walls
In this subsection, the information of floating walls are defined. First of all, total number of floating walls is specified. Then for each floating wall, we should specify its normal vector, a point on the wall, start and end times.

<pre><code>subsection floating walls
  # Total number of floating walls
    set number of floating walls	                = 1
    	subsection wall 0

  # Defining a point on the floating wall
		subsection point on wall
			set x				= 0
			set y				= 0
			set z				= -0.06
		end

  # Defining normal vector of the floating wall
		subsection normal vector
			set nx				= 0	
			set ny				= 0.5
			set nz				= 1
		end

  # Starting time of the floating wall
		set start time				= 0

  # Ending time of the floating wall
		set end time				= 0.2
    	end
end
</code></pre>

## Mesh
This subsection provides information of the simulation geometry and meshing. The simulation geometry shape and size, number of refinements and other required information can be provided here. It should be mentioned that meshes from gmsh can also be defined in this section by setting the type = gmsh

<pre><code>subsection mesh
  # Mesh type
  # Choices are dealii|gmsh
  set type                  				= dealii

  # Grid type in dealii
  set grid type      	     				= hyper_ball

  # Dealii grid arguments
  set grid arguments       				= 0.0, 0.0, 0.0 : 0.1 : true

  # Grid initial refinement
  set initial refinement   				= 3
end
</code></pre>

## Boundary Motion
In this subsection, motion of boundaries are defined. First of all, number of boundary motion is specified. Then for each boundary motion, information of motion are defined. There are two boundary motion types: rotational (around the center) and translational. For rotational motion, rotational speed and rotational vector are required, while for translational motion, the speed should be defined in each direction.

<pre><code>subsection mesh
  # Total number of boundary motion
  set number of boundary motion         		= 1

  # For each motion, we need a separate subsection
    subsection moving boundary 0

  # ID of moving boundary
	set boundary id					= 4

  # Motion type
  # Choices are rotational|translational
        set type              				= rotational

  # Rotational speed magnitude
	set rotational speed				= 2.5

  # Rotational vector
	set rotational vector x				= 1
	set rotational vector y				= 0
	set rotational vector z				= 0
    end

  # OR for translational motion
    subsection moving boundary 0

  # ID of moving boundary
	set boundary id	 				= 4

  # Motion type
  # Choices are rotational|translational
        set type               				= translational

  # Speed in each direction
	set speed x					= 0.15
	set speed y					= 0
	set speed z					= 0
    end
end
</code></pre>


