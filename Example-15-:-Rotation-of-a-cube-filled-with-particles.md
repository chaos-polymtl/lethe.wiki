A three-dimensional discrete element method simulation of rotating cube is performed in this example. The cube rotates around its axis, with rotational speed of 6.28 rad/s.

Total simulation time is equal to 1 s, while time-step, log frequency and output frequency are set equal to 0.00001 s, 1000 and 1000, respectively:
<pre><code>
# --------------------------------------------------
# Simulation and IO Control
#---------------------------------------------------
subsection simulation control
  set time step                              = 1e-5
  set time end                               = 1
  set output path                            = ./out/ #to have the output separately (optional)
  set log frequency			     = 1000
  set output frequency            	     = 1000
end
</code></pre>

In the model parameters section, particle-particle and particle-wall broad and fine search frequencies are defined. We also define the particle contact search size (neighborhood_threshold), contact forces and integration methods. The contact detection method is dynamic, and it needs dynamic contact search size coefficient (a safety factor for dynamic contact search)
<pre><code>
# --------------------------------------------------
# Model parameters
#---------------------------------------------------
subsection model parameters
  set contact detection method 		   		= dynamic
  set dynamic contact search size coefficient	        = 0.9
  set neighborhood threshold				= 1.3
  set particle particle contact force method            = pp_nonlinear
  set particle wall contact force method                = pw_nonlinear
  set rolling resistance torque method			= constant_resistance
  set integration method				= velocity_verlet
end
</code></pre>

In the physical properties section, the physical properties of particles and walls, including diameter and density of particles, Young's modulus, Poisson's ratios, restitution coefficients, friction and rolling frictions of particle and wall are chosen. The gravitational acceleration is also set in this section. Diameter of particles in this example is 5 mm. Total number of particles in this example is 1000.
<pre><code>
#---------------------------------------------------
# Physical Properties
#---------------------------------------------------
subsection physical properties
    set gx            		 	= 0.0
    set gy            		 	= 0.0
    set gz			        = -9.81
    set number of particle types	= 1
    subsection particle type 0
	set size distribution type		     = uniform
    	set diameter            	             = 0.005
    	set number				     = 1000
    	set density particles                        = 1000
    	set young modulus particles         	     = 1000000
    	set poisson ratio particles          	     = 0.3
    	set restitution coefficient particles	     = 0.3
    	set friction coefficient particles           = 0.1
    	set rolling friction particles         	     = 0.05
	end
    set young modulus wall            	= 1000000
    set poisson ratio wall            	= 0.3
    set restitution coefficient wall    = 0.3
    set friction coefficient wall       = 0.1
    set rolling friction wall         	= 0.05
end
</code></pre>

Next, we define the insertion properties, which are insertion method, inserted number of particles at each insertion step, insertion frequency, insertion domain and other information regarding the initial positions of particles inside the insertion domain.
<pre><code>
#---------------------------------------------------
# Insertion Info
#---------------------------------------------------
subsection insertion info
    set insertion method				= uniform
    set inserted number of particles at each time step  = 1000
    set insertion frequency            		 	= 2000000
    set insertion box minimum x            	 	= 0.005
    set insertion box minimum y            	        = 0.005
    set insertion box minimum z            	        = 0.005
    set insertion box maximum x            	        = 0.075
    set insertion box maximum y           	 	= 0.075
    set insertion box maximum z            	        = 0.075
    set insertion distance threshold			= 1.3
end
</code></pre>

The triangulation information, which defines the geometry of the simulated system are defined. The length of the cube is 0.08 m. The initial refinement is of 4 because 0.08/2⁴ >= diameter_particle. 
<pre><code>
#---------------------------------------------------
# Mesh
#---------------------------------------------------
subsection mesh
    set type                 				= dealii
    set grid type      	     				= hyper_cube
    set grid arguments       				= 0:0.08:false
    set initial refinement   				= 4
end
</code></pre>

The rotational speed of the drum is defined here. The rotational speed is 6.28 rad/s, so it's 1 rev for 1s. The grid rotational axis set to 0 means that the rotation is around the x axis set as (1,0,0) mathematically.
<pre><code>
#---------------------------------------------------
# Grid Motion
#---------------------------------------------------
subsection grid motion
    set motion type                 			= rotational
    set grid rotational speed            		= 6.28
    set grid rotational axis		                = 0
end
</code></pre>

This example should be solved using dem_3d solver. The command line should be if you are in the Lethe folder :\
 mpirun -np "number" $path to dem_3d solver$ $path to the prm$ 
<div align="center">
      <a href="https://www.youtube.com/watch?v=StTqXEQ2l-Y">
     <img 
      src="https://yt-embed.herokuapp.com/embed?v=sXBiZG8vlhc" 
      alt="Everything Is AWESOME" 
      style="width:100%;">
      </a>
    </div>