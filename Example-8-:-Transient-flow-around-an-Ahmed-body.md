In this example, a flow is passing across a fixed Ahmed body (simplified version of a car, classical benchmark for aerodynamic simulation tools). The velocity profile of the flow is simulated. The parameter file used is `ahmed.prm`.

The following schematic describes the simulation.

[[images/ahmed_bc.png]]
file:///home/jeannej/Softwares/lethe/examples/08-Ahmed_body/Re5000/animation/test.0001.png


# Provided geometry and meshes

The basic geometry for the Ahmed body is given below. The step parameter `phi` can be changed in the given `.geo` file.

<<put Ahmed body geometry>>

Two meshes are provided, with `phi = 20°` : 
1. **static** : full transfinite with 4 levels of refinement, defined manually

   <<put Ahmed static mesh>>

2. **coarse** : transfinite mesh at the boundary layer and between the car and the road, and automatic free-quad mesh for the rest of the domain

   <<put Amhed body initial mesh>>

In this example, a **coarse** mesh is considered, with `phi = 20°` on the Ahmed body. The mesh is dynamically adapted by the code throughout the simulation.

# Parameter file


# Results
[[images/test.gif]]
