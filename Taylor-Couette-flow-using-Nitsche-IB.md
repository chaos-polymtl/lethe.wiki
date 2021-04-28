In this example, we revisit the flow that we investigated in the [Taylor‐Couette flow](https://github.com/lethe-cfd/lethe/wiki/Example-2-:-Taylor%E2%80%90Couette-flow) example.

The goal of this example is to demonstrate some of the capabilities of Lethe to simulate the flow around complex geometries without meshing them explicitly with a conformal mesh, but instead by using the Nitsche immersed boundary method available within Lethe. 

We simulate the same case as the regular Taylor-Couette flow where the inner cylinder rotates at a constant velocity 
'''Omega''', while the outer cylinder is fixed. The following figure shows the geometry of this problem and the corresponding boundary conditions. Note that the outer cylinder does not rotate, while the inner cylinder rotates anti-clockwise.


[[images/9.png]]

The inner cylinder is represented by an immersed boundary. Consequently, the background mesh is a circle with no holes for the inner cylinder:

<img src="https://github.com/lethe-cfd/lethe/wiki/images/examples_nitsche/background_mesh_taylor-couette.png" width="400" />

The Nitsche Immersed boundary uses particles located at the Gauss quadrature points of the immersed mesh to represent the immersed body. For a thorough explanation of this, we refer the reader to [step-70](https://www.dealii.org/developer/doxygen/deal.II/step_70) of deal.II.

The following figure illustrates the background mesh as well as the particles used to represent the IB on top of it.




Since the analytical solution of this problem is available, we add an analytical solution section to the parameter handler file which contains the solution. This analytical solution can be used to find the numerical simulation error for the velocity and the pressure. 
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
Note that three analytical solutions are set and are separated using semi-colon (";"). The analytical solutions are always set in the following order : `u ; v ; p`.

In this problem, we use second order elements for velocity and first order elements for pressure (Q2-Q1).
<pre><code>
#---------------------------------------------------
# FEM
#---------------------------------------------------
subsection FEM
    set velocity order            = 2
    set pressure order            = 1
    set qmapping all              = true
end
</pre></code>
Note that since the hyper-shell mesh is generated using deal.II, the entire mesh is isoparametric. Consequently, the `qmapping all` option is set to true.

If the user is interested in finding the torque on the outer cylinder, it can be specified in the subsection force of the parameter file:
<pre><code>
#---------------------------------------------------
# Force
#---------------------------------------------------
subsection forces
    set verbosity             = verbose   # Output force and torques in log <quiet|verbose>
    set calculate forces      = false     # Enable force calculation
    set calculate torques     = true     # Enable torque calculation
    set force name            = force     # Name prefix of force files
    set torque name           = torque    # Name prefix of torque files
    set output precision      = 10        # Output precision
    set display precision     = 3         # Log precision
    set calculation frequency = 1         # Frequency of the force calculation
    set output frequency      = 1         # Frequency of file update
end
</pre></code>
For creating the geometry, hyper_shell function is used. It should be mentioned that in 3-dimensions, hyper_shell is used to create a shell between two concentric spheres. In this problem, since we are working in 2-dimensions, hyper_shell can be used to create the geometry.
<pre><code>
#---------------------------------------------------
# Mesh
#---------------------------------------------------
subsection mesh
    set type                 = dealii
    set grid type = hyper_shell
    set grid arguments = 0, 0 : 0.25 : 1 : 4:  true
    set initial refinement   = 3
end
</pre></code>
Using this, the shell between two concentric circles (with centers at the origin of coordinates, inner radius = 0.25 and outer radius = 1) is created.
For setting up the boundary conditions, no slip condition is used for the outer cylinder, while the rotation of the inner cylinder is adjusted by setting the value of u = -y and v = x.
<pre><code>
# --------------------------------------------------
# Boundary Conditions
#---------------------------------------------------
subsection boundary conditions
  set number                  = 2
    subsection bc 1
        set type              = noslip
    end
    subsection bc 0
        set type              = function
        subsection u
            set Function expression = -y
        end
        subsection v
            set Function expression = x
        end
        subsection w
            set Function expression = 0
        end
    end
end
</pre></code>
This example can be solved using the `gls_navier_stokes_2d` solver and `gd_navier_stokes_2d` solver. The velocity distribution in the steady state is illustrated in the following:

[[images/10.png]]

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