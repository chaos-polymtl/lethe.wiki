The objective of this section is to highlight the steps that are necessary to lunch your first simulation after you have cloned and compile the solver.  the objective will be to get your first results.

Step 1: Create a folder to execute the solver. In this example, we are going to use the 2D gls_navier_stokes solver. All the solver that of Lethe can be found in the build folder of your Lethe. Inside of your build folder 6 other folder should be found:  
*  applications 
*  applications_tests
* CMakeFiles 
* Prototypes 
* source 
* tests
 
Inside the folder applications, there is one folder for each type of solver from Lethe. In this case, we open the gls_navier_stokes_2d. Inside this folder, we found the solver itself. The solver is the executable file with that same name as the folder: gls_navier_stokes_2d. This executable file can then be copy and past in any folder of your choice where you wish to lunch your first simulation. In this example, we create a file named first_simulation on the desktop and run the solver from this folder.

[[images/launch_first_sim/step1.PNG]]

Step 2: Add a parameter file to your simulation folder.

This step consists of adding a parameter file in the folder first_simulation. The user who wants to run a simple example could simply copy the parameter fils of an application test for the gls_navier_stokes_2d solver but in this case, we are going to use the base parameter file. A detail description of the parameter file can be found in [this section of the wiki](https://github.com/lethe-cfd/lethe/wiki/Understanding-the-Parameter-file). 