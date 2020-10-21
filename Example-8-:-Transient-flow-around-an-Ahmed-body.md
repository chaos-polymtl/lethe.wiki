
***

**under construction**

***

In this example, a flow is passing across a fixed Ahmed body (simplified version of a car, classical benchmark for aerodynamic simulation tools). The velocity profile of the flow is simulated. The parameter file used is `ahmed.prm`.

The following schematic describes the simulation.

[[images/ahmed_bc.png]]
![ahmed_bc](ahmed_bc.png)

## Geometry and meshes

The basic geometry for the Ahmed body is given below. The step parameter `phi` can be changed in the given `.geo` file.

<<put Ahmed body geometry>>

Two meshes are provided, with `phi = 20°` : 
1. **static** : full transfinite with 4 levels of refinement, defined manually

   <<put Ahmed static mesh>>

2. **coarse** : transfinite mesh at the boundary layer and between the car and the road, and automatic free-quad mesh for the rest of the domain

   <<put Amhed body initial mesh>>

In this example, a **coarse** mesh is considered, with `phi = 20°` on the Ahmed body. The mesh is dynamically adapted by the code throughout the simulation.

## Parameter file


# Results
[[images/test.gif]]

| Heading 1 | Heading 2 | Heading 3 |  
|-----------|:-----------:|-----------:|  
| Cell A1 | Cell A2 | Cell A3 |  
| Cell B1 | Cell B2 | Cell B3<br/>second line of text |

$$
Re = \frac{uL}{\nu}
$$