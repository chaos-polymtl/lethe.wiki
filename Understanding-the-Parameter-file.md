Launching of an application requires an executable of the required solver, and a parameters file (with extension .prm that can refer to a mesh file with extension .msh). After building Lethe, the solver executable files can be found in "$BUILD_FOLDER/applications" directory. For instance, gd_navier_stokes_2d executable is located in the gd_navier_stokes_2d directory. It is recommended to copy mentioned files (solver executable and parameter file) in a separate test folder for your first simulation. Open the terminal in the test folder. In the terminal, you must specify the solver and the parameter file in the following format: "**solver parameter_file**" :
* For example, "./glsNS2d poiseuille2d.prm"

# **Parameters file** (.prm) # 
The parameter file is composed of different subsections that have meaningful titles. In the following, some subsections of a parameter template file are explained. The complete options for the parameter file can be obtained by doing the following:
Go to /lethe/build/applications/navier_stokes_parameter_template/
and run the navier_stokes_parameter_template using the command ./navier_stokes_parameter_template.
Two parameter files are obtained for 2D and 3D respectively. These files contain all options and information regarding the parameters.
To better understand the parameter file, the "mms2d_gls.prm" file will be used.

## Simulation and IO Control ##
This subsection contains the general information of the simulation, including method and the general output names.
<img src="/images/1.png" alt="test image size" height="100px" width="400px">
The available options for the set method are: 
* steady
* bdf1 (1st order backward differentiation)
* bdf2 (2nd order backward differentiation)
* bdf3 (3rd order backward differentiation)
* sdirk2 (2nd order singly diagonally implicit Runge Kutta)
* sdirk3 (3rd order singly diagonally implicit Runge Kutta)

The set output name option allows the determination of the name of the output file of the simulation.

## Physical Properties ##
In this subsection, the physical properties of the materials present in the simulation (for instance, viscosity), are defined. For the "mms2d_gls.prm" file, the only physical property defined is the kinematic viscosity.
[[/images/2.png|ALT TEXT]]

## Mesh ##
This subsection provides information of the simulation geometry and meshing. The simulation geometry shape and size, number of refinements and other required information can be provided here. It should be mentioned that meshes from gmsh can also be defined in this section by setting the type = gmsh.
[[/images/3.png|ALT TEXT]]
The following choices for the mesh type are available:
* gmsh
* dealii 
* primitive
If the primitive type was chosen, the following grid types can be used:
* hyper_cube
* hyper_shell
* cylinder
However, if dealii option was chosen, then all triangulation options available within dealii can be implemented.
The initial refinement number determines the number of refinement that the grid will undergo in the simulation.

## FEM ##
In this subsection, the general information of the finite element method utilized in the simulation are specified. The interpolation orders of velocity and pressure, as well as other options for using high order mapping all over the simulation domain, are defined in this section.

## Boundary conditions ##
This subsection's purpose is defining the boundary conditions associated to the problem. 
[[/images/4.png|ALT TEXT]]
* Number:
This is the number of boundary conditions of the problem. Periodicity between 2 boundaries counts as 1 condition.
* Type <slip|noslip|periodic|function>

## Source term ##
Possible present source terms can be added to the simulation using this subsection. With enabling the source term by setting the set enable = true, the specified function expression is added as a source term to the simulation.

## Analytical Solution ##
If the problem being simulated has a known analytical solution, it can be added in this section by first setting the set enable = true. This allows for calculation of the error in the simulation by comparing the analytical solution with the simulated results.

## Mesh Adaptation Control ##
This subsection controls the mesh adaptation method.
[[/images/5.png|ALT TEXT]]
The different options available for the type of mesh adaptation are:
* none
* uniform
* kelly
If the option kelly is chosen, variables for kelly estimation should be specified:
* velocity
* pressure

## Linear Solver Control and Non-Linear Solver Control ##
In these subsections, the control options of linear and non-linear solvers are specified. These control options may include solution method, maximum number of iterations, tolerance, residual precision and preconditioner information.
[[/images/6.png|ALT TEXT]]
The options for iterative linear solver are:
* gmres
* bicgstab
* amg
On coarse meshes, the gmres/bicgstab solver with ILU preconditioning is more efficient. As the number of mesh elements increase, the amg solver is the most efficient. Generally, at 1M elements,
the amg solver always outperforms the gmres or bicgstab.
The options for the non-linear solver are: 
* newton
* skip_newton
State whether from the non-linear solver should be printed Choices are:
* quiet
* verbose

## Post-Processing ##
This subsection controls the post-processing options. For instance, the user can define to obtain enstrophy or kinetic energy in the post-processing.

# **Visualization** # 
Once the solver executable and parameter file are provided, the simulation can be started. After finishing the simulation, user can open the output files (with extension .vtu in the test folder) using visualization software, such as ParaView.
