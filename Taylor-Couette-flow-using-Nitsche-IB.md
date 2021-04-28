In this example, we revisit the flow that we investigated in the [Taylor‐Couette flow](https://github.com/lethe-cfd/lethe/wiki/Example-2-:-Taylor%E2%80%90Couette-flow) example.

The goal of this example is to demonstrate some of the capabilities of Lethe to simulate the flow around complex geometries without meshing them explicitly with a conformal mesh, but instead by using the Nitsche immersed boundary method available within Lethe. 

We simulate the same case as the regular Taylor-Couette flow where the inner cylinder rotates at a constant velocity 
'''Omega''', while the outer cylinder is fixed. The following figure shows the geometry of this problem and the corresponding boundary conditions. Note that the outer cylinder does not rotate, while the inner cylinder rotates anti-clockwise.

<p align="center">
<img src="https://github.com/lethe-cfd/lethe/wiki/images/9.png" width="400" style="center"/>
</p>

The inner cylinder is represented by an immersed boundary. Consequently, the background mesh is a circle with no holes for the inner cylinder:

<pre><code>
subsection mesh
	set type = dealii
	set grid type = hyper_ball
	set grid arguments = 0, 0 : 1 : true
	set initial refinement = 3
end
</pre></code>

<p align="center">
<img src="https://github.com/lethe-cfd/lethe/wiki/images/examples_nitsche/background_mesh_taylor-couette.png" width="400" style="center"/>
</p>

The Nitsche Immersed Boundary (IB) uses particles located at the Gauss quadrature points of the immersed mesh to represent the immersed body. For a thorough explanation of this, we refer the reader to [step-70](https://www.dealii.org/developer/doxygen/deal.II/step_70) of deal.II.

The Nitsche IB is parametrized using the following section in the parameter file:
<pre><code>
# --------------------------------------------------
# Nitsche
#---------------------------------------------------
subsection nitsche
  set beta = 10

  set number of solids = 1
  subsection nitsche solid 0
	  subsection mesh
		  set type = dealii
		  set grid type = hyper_ball
		  set grid arguments = 0, 0 : 0.25 : true
		  set initial refinement = 7
	  end
	  subsection solid velocity
		  set Function expression = -y ; x
	  end
          set enable particles motion		= false
  end
  set calculate torques on solid = true
  set verbosity = verbose
end
</pre></code>

The `beta` coefficient is a parameter used to enforce the Nitsche IB. It's value is generally between 1 and 100. A value of 10 is reasonable. Then, we specify the number of Nitsche IB. For each Nitsche IB, a mesh representing the immersed solid has to be specified.  Additionally, the velocity of the Nitsche IB is specified using the `solid velocity` subsection. Finally, the motion of the particle is disabled. This means that even if the IB has a non-zero velocity, it will not be moved. In this case, this is because our problem has rotation symmetry and we will be seeking steady-state solutions. We note that in this problem, the Nitsche solid grid has the same dimension as the background grid. This is necessary for 2D simulations. Additionally, the Nitsche solid grid is well-refined to ensure that at approximately each fluid cell contains one particle of the immersed body. Finally, we enable the calculation of the torque on the Nitsche IB by setting `calculate torsque on solid` to true.

The following figure illustrates the background mesh as well as the particles used to represent the IB on top of it:

<p align="center">
<img src="https://github.com/lethe-cfd/lethe/wiki/images/examples_nitsche/taylor_couette_with_nitsche_mesh.png" width="400" style="center"/>
</p>

Like in the first Taylor-Couette example, we add an analytical solution section to the parameter handler file. This analytical solution can be used to find the numerical simulation error for the velocity and the pressure. 
<pre><code>
# --------------------------------------------------
# Analytical Solution
#---------------------------------------------------
subsection analytical solution
  set enable                 = true
    subsection uvw
            set Function constants = eta=0.25, ri=0.25, A=-0.06666666666666667, B=0.06666666666666666667
            set Function expression = -sin(atan2(y,x))*(-(eta*eta) / (1-eta*eta)* sqrt(x*x+y*y)+ ri*ri/(1-eta*eta)/sqrt(x*x+y*y)); cos(atan2(y,x))*(-(eta*eta) / (1-eta*eta)* sqrt(x*x+y*y)+ ri*ri/(1-eta*eta)/sqrt(x*x+y*y)) ; A*A*(x^2+y^2)/2 + 2 *A*B *ln(sqrt(x^2+y^2)) - 0.5*B*B/(x^2+y^2)
    end
end
</pre></code>

In this problem, we use first order elements for velocity and first order elements for pressure (Q1-Q1).
<pre><code>
#---------------------------------------------------
# FEM
#---------------------------------------------------
subsection FEM
    set velocity order            = 1
    set pressure order            = 1
    set qmapping all              = true
end
</pre></code>
As we will see further down the line, the Nitsche IB method reduces the global order of convergence to 1 since the boundary only represented approximatively.

Even if we output the torque on the Nitsche solid, we are still interested in calculating it on the outer cylinder. Consequently, we set the `forces` subsection accordingly:
<pre><code>
#---------------------------------------------------
# Force
#---------------------------------------------------
subsection forces
    set verbosity             = verbose   # Output force and torques in log <quiet|verbose>
    set calculate torques     = true     # Enable torque calculation
    set torque name           = torque    # Name prefix of torque files
    set calculation frequency = 1         # Frequency of the force calculation
    set output frequency      = 1         # Frequency of file update
end
</pre></code>

For setting up the boundary conditions, no slip condition is used for the outer cylinder.
<pre><code>
# --------------------------------------------------
# Boundary Conditions
#---------------------------------------------------
subsection boundary conditions
  set number                  = 1
    subsection bc 0
        set type              = noslip
    end
end
</pre></code>

We first solve this problem on a serie of 5 consequently uniformly refined meshes.
<pre><code>
# --------------------------------------------------
# Simulation Control
#---------------------------------------------------
subsection simulation control
  set method                  = steady
  set number mesh adapt       = 4
  set output name             = taylor_couette_22
  set output frequency        = 1
  set output path             = ./
end
</pre></code>

<pre><code>
# --------------------------------------------------
# Mesh Adaptation Control
#---------------------------------------------------
subsection mesh adaptation
  set type                    = uniform
end
</pre></code>

This example can be solved only using the `gls_nitsche_navier_stokes_22` solver.

The evolution of the L2 error i
The torques are obtained from the output files named torque00.dat and torque01.dat. It can be noticed that the torques are in the z direction as expected for such problem. We get two torques because we have two cylinders. On the inner cylinder, a torque is required to keep the cylinder in motion since viscosity is "stopping" the rotation. On the outer cylinder, a torque is required to keep the cylinder static (Newton third's law). With every refinement, the toques are getting closer to each other since ideally, they should have the same magnitude but opposite signs to prevent the outer cylinder from spinning.

<pre><code>
time         T_x          T_y           T_z      
0000000000 0.0000000000 0.0000000000 -0.8192063236
0000000000 0.0000000000 0.0000000000 -0.8319958824
0000000000 0.0000000000 0.0000000000 -0.8361362740
</pre></code>
<pre><code>
time         T_x          T_y          T_z      
0000000000 0.0000000000 0.0000000000 0.8357076779
0000000000 0.0000000000 0.0000000000 0.8372702320
0000000000 0.0000000000 0.0000000000 0.8376393910
</pre></code>