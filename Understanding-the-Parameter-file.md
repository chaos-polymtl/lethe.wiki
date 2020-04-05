Launching of an application requires an executable of the required solver, and a parameters file (with extension .prm if it uses the parameter file format, or .json if it uses the JSON file format). The parameter file controls all aspect of Lethe and drives the simulation. This section aims at describing the various parameters available within Lethe.

# **Parameters file** (.prm) # 

The parameter file is composed of different subsections that have meaningful titles. In the following, the principal subsections of a parameter template file are explained. The complete options for the parameter file can be obtained by doing the following:
* Go to /lethe/build/applications/navier_stokes_parameter_template/
* Run the navier_stokes_parameter_template using the command ./navier_stokes_parameter_template.
Two parameter files are obtained for 2D and 3D respectively. These files contain all options and information regarding the parameters that can be used to run a simulation.

In the parameter file format, the parameters are established one by one using the following syntax: 'set time end = 10' would fixe the end time to 10. The arguments can be either doubles, integers, strings or a choice between a pre-defined number of variable. In the parameter files, comments are preceded by the sharp symbol (e.g. '#comment').

## Simulation Control ##
This subsection contains the general information of the simulation, including the time integratin method and the general output names. It is the most commonly modified section for a simulation.

<pre><code>subsection simulation control
  # Maximal number of vtu output files. 
  set group files          = 1

  # The time-stepping method.
  # Choices are steady|bdf1|bdf2|bdf3|sdirk2|sdirk3.
  set method               = steady

  # Number of mesh adaptation (for steady simulations)
  set number mesh adapt    = 0

  # Output frequency
  set output frequency     = 1

  # File output name
  set output name          = out

  # File output prefix
  set output path          = ./

  # Subdivision of mesh cell in postprocessing
  set subdivision          = 1

  # Time step value
  set time end             = 1

  # Time step value
  set time step            = 1.
end
</code></pre>

* The `group files` parameter controls the number of vtu files generated in a parallel simulation. This parameters allows to reduce the number of files generated when the simulation is ran with a large number of processors. Setting group files to 1 ensures that there is a single vtu file generated. In this case, the file is written using MPI IO functionnalities. The value for this parameter should always be a compromise between keeping  a low number of file but preventing excessive MPI communications.

* The `method` parameter controls the time-stepping method use. The available options are: 
    * steady (steady-state simulation)
    * bdf1 (1st order backward differentiation)
    * bdf2 (2nd order backward differentiation)
    * bdf3 (3rd order backward differentiation)
    * sdirk2 (2nd order singly diagonally implicit Runge Kutta)
    * sdirk3 (3rd order singly diagonally implicit Runge Kutta)

* The `output frequency` controls after which number of iteration the results are written

* The `output name` and `output path` control the name of the output files and the

* The `subdivision` parameter enables sub-division of the mesh cells to enable visualization of high-order results with paraview

* The `time end` parameter indicates at which value of the time to end the simulations if they are transient

* The `time step` parameter controls the value of the time step. At the current moment, only constant time-stepping is supported by Lethe, but dynamic time-stepping controlled by the CFL is planned in the short term.


## Physical Properties ##
In this subsection, the physical properties of the materials present in the simulation (for instance, viscosity), are defined. For the CFD solver, the only physical property defined is the kinematic viscosity.

<pre><code>subsection physical properties
  # Kinematic viscosity
  set kinematic viscosity = 1
end
</code></pre>


## Mesh ##
This subsection provides information of the simulation geometry and meshing. The simulation geometry shape and size, number of refinements and other required information can be provided here. It should be mentioned that meshes from gmsh can also be defined in this section by setting the type = gmsh.

<pre><code>subsection mesh
  # GMSH file name
  set file name          = none
  set grid arguments     = -1 : 1 : false
  set grid type          = hyper_cube

  # Initial refinement of the mesh
  set initial refinement = 0

  # Type of mesh Choices are <gmsh|dealii>.
  set type               = dealii
end
</code></pre>

* The following choices for the mesh type are available:
    * gmsh. If the gmsh type is chosen, a `.msh` file generated from GMSH can be used. In this case, the grid file name must be specified in the `file name` variable.

   * dealii. If the dealii type is chosen, dealii grid generator files can be used. For additional documentation on these grids, you can consult the [deal.II documentation](https://www.dealii.org/current/doxygen/deal.II/namespaceGridGenerator.html). In this case, the arguments for the grid generation are put in the `grid arguments` parameter. 

* The initial refinement number determines the number of refinement that the grid will undergo in the simulation before the simulation is ran. This allows one to automatically refine a coarse grid.

## FEM ##
In this subsection, the general information of the finite element method utilized in the simulation are specified. The interpolation orders of velocity and pressure, as well as other options for using high order mapping all over the simulation domain, are defined in this section.

<pre><code>subsection FEM
  # interpolation order pressure
  set pressure order    = 1

  # Apply high order mapping everywhere
  set qmapping all      = false

  # Number of quadrature points
  set quadrature points = 0

  # interpolation order velocity
  set velocity order    = 1
end
</code></pre>

* The `qmapping all` option enables the use of isoparametric elements everywhere in the domain. By default these are only used on the elements which have a boundary face

* The `quadrature points` option controls the number of quadrature point. When a value less than 1 is given, the number of quadrature point is automatically defaulted to the velocity order+1

## Boundary conditions ##
This subsection's purpose is defining the boundary conditions associated to the problem. 

[[/images/4.png|width=400px]]

* Number:
This is the number of boundary conditions of the problem. Periodicity between 2 boundaries counts as 1 condition.
* Type <slip|noslip|periodic|function>

## Source term ##
Possible present source terms can be added to the simulation using this subsection. With enabling the source term by setting the set enable = true, the specified function expression is added as a source term to the simulation.

## Analytical Solution ##
If the problem being simulated has a known analytical solution, it can be added in this section by first setting the set enable = true. This allows for calculation of the error in the simulation by comparing the analytical solution with the simulated results.

## Mesh Adaptation Control ##
This subsection controls the mesh adaptation method.

[[/images/5.png|width=400px]]

The different options available for the type of mesh adaptation are:
* none
* uniform
* kelly
If the option kelly is chosen, variables for kelly estimation should be specified:
* velocity
* pressure

## Linear Solver Control and Non-Linear Solver Control ##
In these subsections, the control options of linear and non-linear solvers are specified. These control options may include solution method, maximum number of iterations, tolerance, residual precision and preconditioner information.

[[/images/6.png|width=400px]]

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
