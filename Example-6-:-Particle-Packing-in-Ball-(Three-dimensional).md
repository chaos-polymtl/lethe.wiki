A three-dimensional discrete element method simulation of particle packing in a ball (sphere) geometry is performed in this example.
Total simulation time is equal to 1 s, while time-step, log frequency and output frequency are set equal to 0.00001, 1000 and 1000, respectively:
<pre><code>
# --------------------------------------------------
# Simulation and IO Control
#---------------------------------------------------
subsection simulation control
  set time step                 			 = 1e-5
  set time end       					 = 1
  set log frequency				         = 1000
  set output frequency            			 = 1000
end
</code></pre>

In the model parameters section, particle-particle and particle-wall broad and fine search frequencies are defined. We also define the particle contact search size (neighborhood_threshold), contact forces and integration methods:
<pre><code>
# --------------------------------------------------
# Model parameters
#---------------------------------------------------
subsection model parameters
  set pp_broad_search_frequency                 	 = 10
  set pp_fine_search_frequency                 		 = 10
  set pw_broad_search_frequency      			 = 10
  set neighborhood_threshold				 = 1.5
  set pp_contact_force_method                   	 = pp_nonlinear
  set pw_contact_force_method                   	 = pw_nonlinear
  set integration_method				 = velocity_verlet
end
</code></pre>

In the physical properties section, the physical properties of particles and walls, including diameter and density of particles, Young's modulus, Poisson's ratios, restitution coefficients, friction and rolling frictions of particle and wall are chosen. The gravitational acceleration is also set in this section. It should be mentioned that in this example the gravitational acceleration is a three-dimensional vector, despite the two-dimensional example (Example 5).
<pre><code>
#---------------------------------------------------
# Physical Properties
#---------------------------------------------------
subsection physical properties
    set gx            		 			= 0.0
    set gy            		 			= 0.0
    set gz            		 			= -9.81
    set diameter            	 			= 0.005
    set density            	 			= 2000
    set Youngs_modulus_particle         		= 1000000
    set Youngs_modulus_wall            			= 1000000
    set Poisson_ratio_particle          		= 0.3
    set Poisson_ratio_wall            			= 0.3
    set restitution_coefficient_particle		= 0.95
    set restitution_coefficient_wall           		= 0.95
    set friction_coefficient_particle         		= 0.05
    set friction_coefficient_wall         		= 0.05
    set rolling_friction_particle         		= 0.1
    set rolling_friction_wall         	      	  	= 0.1
end
</code></pre>

Next, we define the insertion properties, which are insertion method, total number of particles, inserted number of particles at each insertion step, insertion frequency, insertion domain and other information regarding the initial positions of particles inside the insertion domain:
<pre><code>
#---------------------------------------------------
# Insertion Info
#---------------------------------------------------
subsection insertion info
    set insertion_method				= non_uniform
    set n total              				= 5000
    set Inserted number of particles at each time step  = 1000
    set Insertion frequency            		 	= 15000
    set Insertion box minimum x            	 	= -0.05
    set Insertion box minimum y            	        = -0.05
    set Insertion box minimum z            	        = -0.03
    set Insertion box maximum x            	        = 0.05
    set Insertion box maximum y           	 	= 0.05
    set Insertion box maximum z            	        = 0.07
    set Insertion distance threshold			= 2
    set Insertion random number range			= 0.75
    set Insertion random number seed			= 19
end
</code></pre>

Finally, the triangulation information, which defines the geometry of the simulated system are defined. The radius of the packing domain sphere in this case is equal to 0.1 m and the center of the sphere is located at (0, 0, 0):
<pre><code>
#---------------------------------------------------
# Mesh
#---------------------------------------------------
subsection mesh
    set type                 = dealii
    set grid type      	     = hyper_ball
    set grid arguments       = 0.0, 0.0, 0.0 : 0.1 : false
    set initial refinement   = 3
end
</code></pre>

This example should be solved using dem_3d solver.
The particle are packed inside the defined sphere:

[[images/15.jpeg]]