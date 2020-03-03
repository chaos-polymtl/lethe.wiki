Launching of an application requires an executable of the required solver, and a parameters file (with extension .prm that can refer to a mesh file with extension .msh). After building Lethe, the solver executable files can be found in "$BUILD_FOLDER/applications" directory. For instance, gd_navier_stokes_2d executable is located in the gd_navier_stokes_2d directory. It is recommended to copy mentioned files (solver executable and parameter file) in a separate test folder for your first simulation. Open the terminal in the test folder. In the terminal, you must specify the solver and the parameter file in the following format: "**solver parameter_file**" :
* For example, "./glsNS2d poiseuille2d.prm"

# **Parameters file** (.prm) # 
The parameter file is composed of different subsections that have meaningful titles. In the following, some subsections of a parameter template file are explained.

## Simulation and IO Control ##
This subsection contains the general information of the simulation, including method and the general output names.

## Physical Properties ##
In this subsection, the physical properties of the materials present in the simulation (for instance, viscosity), are defined.

## Mesh ##
This subsection provides information of the simulation geometry and meshing. The simulation geometry shape and size, number of refinements and other required information can be provided here. It should be mentioned that meshes from gmsh can also be defined in this section by setting the type = gmsh.

## FEM ##
In this subsection, the general information of the finite element method utilized in the simulation are specified. The interpolation orders of velocity and pressure, as well as other options for using high order mapping all over the simulation domain, are defined in this section.

## Boundary conditions ##
This subsection's purpose is defining the boundary conditions associated to the problem. 
* Number:
This is the number of boundary conditions of the problem. Periodicity between 2 boundaries counts as 1 condition.
* Type <slip|noslip|periodic|function>

## Source term ##
Possible present source terms can be added to the simulation using this subsection. With enabling the source term, the specified function expression is added as a source term to the simulation.

## Mesh Adaptation Control ##
This subsection controls the mesh adaptation method.

## Linear Solver Control and Non-Linear Solver Control ##
In these subsections, the control options of linear and non-linear solvers are specified. These control options may include solution method, maximum number of iterations, tolerance, residual precision and preconditioner information.

## Post-Processing ##
This subsection controls the post-processing options. For instance, the user can define to obtain enstrophy or kinetic energy in the post-processing.

# **Visualization** # 
Once the solver executable and parameter file are provided, the simulation can be started. After finishing the simulation, user can open the output files (with extension .vtu in the test folder) using visualization software, such as ParaView.
