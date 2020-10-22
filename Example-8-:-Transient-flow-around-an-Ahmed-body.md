
***

**under construction**

***

In this example, a flow is passing across a fixed Ahmed body (simplified version of a car, classical benchmark for aerodynamic simulation tools). The velocity profile of the flow is simulated. The parameter file used is `ahmed.prm`.

The following schematic describes the simulation.

[[images/example_8_Ahmed/ahmed_bc.png =500x400]]

<img src="./images/example_8_Ahmed/ahmed_bc.png" width="50">

![](./images/example_8_Ahmed/ahmed_bc.png)

* bc = 0 (No slip boundary condition)
* bc = 1 (u = 1; flow in the x-direction)
* bc = 2 (Slip boundary condition)

## Geometry and mesh

The basic geometry for the Ahmed body is given below, as defined in [Ahmed and al., 1984](https://flowvision.ru/images/articles/2020/Add_files/Ahmed_1984.pdf).

[[images/example_8_Ahmed/ahmed_geometry.png]]

Geometry parameters can be adapted in the "Parameters" section of the `.geo` file, as shown below. Namely the step parameter `phi` can be easily adapted.

<pre><code>
//===========================================================================
//Parameters
//===========================================================================
unit = 1000; //length unit : 1 -> mm ; 1000 -> m
phi = 20; //angle at rear, variable
esf = 2.0e-1; //element size factor, used in the free quad mesh

//Ahmed body basic geometry
L = 1044/unit;
H = 288/unit;
R = 100/unit;
Hw = 50/unit; //wheel height (height from the road)
Ls = 222/unit; //slope length

//Fluid domain
xmin = -500/unit;
ymin = -Hw;
xmax = 2500/unit;
ymax = 1000/unit;
</pre></code>

The initial mesh is built with [Gmsh](https://gmsh.info/#Download). It is defined as transfinite at the body boundary layer and between the body and the road, and free for the rest of the domain. The mesh is dynamically refined throughout the simulation.

[[images/example_8_Ahmed/ahmed_mesh.png]]

## Parameter file
The initial condition and boundary conditions are defined as in [Example 3](https://github.com/lethe-cfd/lethe/wiki/Example-3-:-2D-flow-around-a-cylinder).

Reynolds

Time integration

<pre><code>
# --------------------------------------------------
# Simulation Control
#---------------------------------------------------
subsection simulation control
  set method                  = bdf1
  set output frequency        = 1
  set output name             = ahmed-output
  set output path             = ./Re5000/
  set time end                = 2
  set time step		      = 0.005
end
</pre></code>

## Results
[[images/test.gif]]

| Re =  | Heading 2 | Heading 3 |  
|-----------|:-----------:|-----------:|  
| Cell A1 | Cell A2 | Cell A3 |  
| Cell B1 | Cell B2 | Cell B3<br/>second line of text |

$Re = \frac{uL}{\nu}$