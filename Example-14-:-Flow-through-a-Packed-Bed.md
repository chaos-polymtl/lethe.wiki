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
We need to pack the particles in the middle of the cylinder. Therefore, we create a stopper (floating wall) somewhere below the center of the cylinder. We chose the point with an x-coordinate of -0.01 to create the wall. We then define a normal to the wall at this point. This is shown in:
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
