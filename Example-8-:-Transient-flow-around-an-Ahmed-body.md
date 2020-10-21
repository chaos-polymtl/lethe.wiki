In this example, a flow is passing across a fixed Ahmed body (simplified version of a car, classical benchmark for aerodynamic simulation tools). The velocity profile of the flow is simulated. The parameter file used is `ahmed.prm`.

The basic geometry for the Ahmed body is given below. The step parameter `phi` can be changed in the given `.geo` file. In this example, `phi = 20°`.

<<put Ahmed body geometry>>

The following schematic describes the simulation.

<<put Ahmed body BC>>

Two meshes are provided : 
1. **static** : full transfinite with 4 levels of refinement, defined manually
2. **coarse** : transfinite mesh at the boundary layer and between the car and the road, all 

<<put Amhed body initial mesh>>