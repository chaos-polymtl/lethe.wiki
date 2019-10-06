The launching of an application required an executable, the solver, and a parameters file (.prm) that can refer to a mesh file (.msh). In the terminal, you must specify the solver and the parameters file this way "**solver parameter_file**" :
* For example, "./glsNS2d poiseuille2d.prm"

# Parameters file (.prm) # 
The parameter file is composed of different subsections that have meaningful titles. Here are some parameters with an additional explanation.

## Verbosity <quiet|verbose> ## 
The verbosity is a parameter dictating how much the program "talks" during its run, giving details such as processing time repartition.

## Number mesh adapt ## 
This is the number of mesh refinings that the program will perform after it found the first solution. For no refining, use "0".

## Boundary conditions (section) ##
This section's purpose is defining the boundary conditions associated to the problem. 
* Number:
This is the number of boundary conditions of the problem. Periodicity between 2 boundaries counts as 1 condition.
* Type <slip|noslip|periodic|function>