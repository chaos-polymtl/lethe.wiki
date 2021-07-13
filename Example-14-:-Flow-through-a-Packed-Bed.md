This example simulates air flow through a packing of particles. First, we use Lethe-DEM to fill the bed with particles. Then, we use GLS_VANS solver within Lethe to simulate air flow through the packed bed.

## DEM Simulation
In this example, we are simulation a cylindrical packed bed that has a half length of 0.1 m, and a radius of 0.01 m. We use the GridGenerator::subdivided_cylinder function of Deal.II in order to generate the mesh. The cylinder is divided 16 times in the x direction. The following portion of the DEM parameter file shows the function called:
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
A simulation time of 0.6 s was chosen with a time step of 1e-5. We store the output files generated in the folder output_dem:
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
The section on model parameters is explained in the [Silo example](https://https://github.com/lethe-cfd/lethe/wiki/Example-13-:-Silo). We show the chosen parameters for this section:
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
The physical properties section of the particles