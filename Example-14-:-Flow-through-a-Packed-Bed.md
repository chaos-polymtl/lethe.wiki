This example simulates air flow through a packing of particles. First, we use Lethe-DEM to fill the bed with particles. Then, we use GLS_VANS solver within Lethe to simulate air flow through the packed bed. The parameter files associated with this example can be found in the CFD-DEM example folder.

## DEM Simulation
We first introduce the different sections of the parameter file (packing_in_cylinder.prm) needed to run this simulation. In this example, we are simulation a cylindrical packed bed that has a half length of 0.1 m, and a radius of 0.01 m. We use the GridGenerator::subdivided_cylinder function of Deal.II in order to generate the mesh. The cylinder is divided 16 times in the x direction. The following portion of the DEM parameter file shows the function called:
<pre><code>
#---------------------------------------------------
# Mesh
#---------------------------------------------------
subsection mesh
    set type                 				= dealii
    set grid type            				= subdivided_cylinder
    set grid arguments       				= 16:0.01:0.1
    set initial refinement   				= 1
end
</pre></code>
A simulation time of 0.6 s was chosen with a time step of 1e-5. It it important to choose a long enough time as to allow all particles to come to rest. We store the output files generated in the folder output_dem:
<pre><code>
# --------------------------------------------------
# Simulation and IO Control
#---------------------------------------------------
subsection simulation control
  set time step                 			 = 0.00001
  set time end       					 = 0.6
  set log frequency				         = 1000
  set output frequency            			 = 1000
  set output path                                      = ./output_dem/
end
</pre></code>
The volume averaged Navier STokes (VANS) solver requires reading several DEM files. For this, we have to write the DEM simulation information. This is done by enabling the check-pointing option in the restart subsection. We give the written files a prefix "dem" set in the "set filename" option.
<pre><code>
#---------------------------------------------------
# Restart
#---------------------------------------------------
subsection restart
	set checkpoint					 = true
	set frequency 					 = 1000
	set restart       				 = false
	set filename      				 = dem
end
</pre></code>
The section on model parameters is explained in the [Silo example](https://github.com/lethe-cfd/lethe/wiki/Example-13-:-Silo). We show the chosen parameters for this section:
<pre><code>
# --------------------------------------------------
# Model parameters
#---------------------------------------------------
subsection model parameters
  set contact detection method 		   		 = dynamic
  set contact detection frequency                 	 = 10
  set neighborhood threshold				 = 1.8
  set particle particle contact force method             = pp_nonlinear
  set particle wall contact force method                 = pw_nonlinear
  set integration method				 = velocity_verlet
end
</pre></code>
The physical properties section of the particles allows us to determine the different parameters related to the particle such as its density, diameter, and the different coefficients that dictates the collision behaviour of the particles. Also, in this section we define the total number of particles for the simulation.
<pre><code>
#---------------------------------------------------
# Physical Properties
#---------------------------------------------------
subsection physical properties
    set gx            		 			= -9.8
    set gy            		 			= 0.0
    set gz						= 0
    set number of particle types	                = 1
    subsection particle type 0
		set size distribution type		= uniform
    		set diameter            	 	= 0.001
    		set number				= 10000
    		set density            	 		= 2500
    		set young modulus particle         	= 1000000
    		set poisson ratio particle          	= 0.3
    		set restitution coefficient particle	= 0.2
    		set friction coefficient particle       = 0.1
    		set rolling friction particle         	= 0.2
	end
    set young modulus wall            			= 1000000
    set poisson ratio wall            			= 0.3
    set restitution coefficient wall           		= 0.2
    set friction coefficient wall         		= 0.1
    set rolling friction wall         	      	  	= 0.3
end
</pre></code>
The insertion info section allows us to control the insertion of particles at each time step. This section is already explained in the [Silo example](https://github.com/lethe-cfd/lethe/wiki/Example-13-:-Silo). However, further information regarding the information box will be given. The volume of insertion box should be large enough to fit all particles. Also, its bounds should be located within the mesh generated in the Mesh subsection.
<pre><code>
#---------------------------------------------------
# Insertion Info
#---------------------------------------------------
subsection insertion info
    set insertion method				= non_uniform
    set inserted number of particles at each time step  = 500
    set insertion frequency            		 	= 1000
    set insertion box minimum x            	 	= 0
    set insertion box minimum y            	        = -0.01
    set insertion box minimum z            	        = 0
    set insertion box maximum x            	        = 0.1
    set insertion box maximum y           	 	= 0.01
    set insertion box maximum z            	        = 0.01
    set insertion distance threshold			= 2.2
    set insertion random number range			= 0.5
    set insertion random number seed			= 19
end
</pre></code>
We need to pack the particles in the middle of the cylinder. Therefore, we create a stopper (floating wall) somewhere below the center of the cylinder. We chose the point with an x-coordinate of -0.01 to create the wall. We then define a normal to the wall at this point. Make sure that the end time of the floating wall is bigger than the simulation time to ensure that the particles remain suspended. This is shown in:
<pre><code>
#---------------------------------------------------
# Floating walls
#---------------------------------------------------
subsection floating walls
    set number of floating walls	                = 1
    	subsection wall 0
		subsection point on wall
			set x				= -0.01
			set y				= 0
			set z				= 0
		end
		subsection normal vector
			set nx				= 1	
			set ny				= 0
 			set nz 				= 0
		end
		set start time				= 0
		set end time				= 2
   	end
end
</pre></code>
The simulation can be run either on a single processor:
<pre><code>
path_to_dem_application/dem_3d packing_in_cylinder.prm 
</pre></code>
 or in parallel (where 8 represent the number of processors):
<pre><code>
mpirun -np 8 path_to_dem_application/dem_3d packing_in_cylinder.prm
</pre></code>
The resulting packed bed is shown below.

[[images/packed_bed.png]]

## CFD Simulation
The CFD simulation is to be carried out using the packed bed simulated in the previous step. We will discuss the different parameter file sections. The mesh section is identical to that of the DEM so it will not be shown here. The simulation was run for 0.5 s with a time step of  0.002 s. The time scheme chosen for the simulation is first order backward difference method (BDF1). The simulation control section is shown:
<pre><code>
# --------------------------------------------------
# Simulation and IO Control
#---------------------------------------------------
subsection simulation control
  set method                  = bdf1
  set number mesh adapt       = 0
  set output name              = result_
  set output frequency	  	= 1
  set startup time scaling         = 0.6
  set time end                     = 0.5
  set time step                    = 0.002
  set subdivision             = 1 
  set log precision     = 10 
  set output path                  	 = ./output/
end
</pre></code>
The physical properties subsection allows us to determine the density and viscosity of the fluid. We choose a density of 1 and viscosity of 0.00001 as to simulate the flow of air. For the initial conditions, we choose zero initial conditions for the velocity. For the boundary conditions, we choose a slip boundary condition on the walls of the cylinder (ID = 0) and an inlet velocity of 0.2 m/s at the lower face of the cylinder (ID = 1). 
The additional sections that define the VANS solver are the void fraction subsection and the CFD-DEM subsection. Since we are calculating the void fraction using the packed bed of the DEM simulation, we set the mode to "dem". For this, we need to read the dem files which we already wrote using check-pointing. We therefore set the read dem to "true" and specify the prefix of the dem files to be read. In order to ensure that our void fraction project is bounded, we choose an upper bound limit of 1. We decide not to lower bound the void fraction and thus attributed a value of 0 to the L2 lower bound parameter. We now choose a smoothing factor for the void fraction as to reduce discontinuity which can lead to oscillations in the velocity. The factor we choose is around the square of twice the particle's diameter. We also enable grad_div stabilisation in order to improve local mass conservation.  Finally, we determine the drag model to be used for the calculation of particle-fluid forces. Currently, Difelice model and Rong model are supported.
<pre><code>
#---------------------------------------------------
# Void Fraction
#---------------------------------------------------
subsection void fraction
   set mode = dem
   set read dem = true
   set dem file name = dem
   set l2 smoothing factor = 0.000005
   set l2 lower bound = 0.15
   set l2 upper bound = 1
end
</pre></code>
<pre><code>
#---------------------------------------------------
# CFD-DEM
#---------------------------------------------------
subsection cfd-dem
   set shock capturing = false
   set reference velocity = 0.5
   set grad div = true
   set full stress tensor = false
   set drag model = difelice
end
</pre></code>
Finally, the linear and non-linear solver controls are defined.
<pre><code>
# --------------------------------------------------
# Non-Linear Solver Control
#---------------------------------------------------
subsection non-linear solver
  set tolerance               = 1e-9
  set max iterations          = 10
  set verbosity               = verbose
end
</pre></code>

<pre><code>
# --------------------------------------------------
# Linear Solver Control
#---------------------------------------------------
subsection linear solver
  set method                                 = gmres
  set max iters                              = 5000
  set relative residual                      = 1e-3
  set minimum residual                       = 1e-11
  set ilu preconditioner fill                = 1
  set ilu preconditioner absolute tolerance  = 1e-14
  set ilu preconditioner relative tolerance  = 1.00
  set verbosity                              = verbose
  set max krylov vectors                     = 200
end
</pre></code>
The simulation is run using the gls_vans_3d application as per the following command:
<pre><code>
path_to_vans_application/gls_vans_3d parameter_file.prm 
</pre></code>
The results are shown in the plots below. We visualise the velocity of the fluid, the void fraction calculated using the particles' locations, and the pressure drop resulting from the particle-fluid interactions (drag). The plots to the right show the local distribution of the quantities at the center-line of the cylinder.
[[images/packed_bed_vel.png]].
[[images/packed_bed_p.png]].
