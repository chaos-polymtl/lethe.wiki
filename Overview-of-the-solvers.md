Finite Element Method solvers for Fluid Dynamic and Multiphysic simulations:
 * **GLS Navier-Stokes**: standard **G**alerkin finite element method augmented with **L**east **S**quare consistent stabilization, used to solve the Navier-Stokes equations. This is the base for the child solvers GLS Sharp Navier-Stokes and GLS Nitsche Navier-Stokes. _add link to group articles_. Applications of this solver are:
   * `gls_navier_stokes_2d`: [Example 1](https://github.com/lethe-cfd/lethe/wiki/Example-1--:-Lid%E2%80%90Driven-Cavity-Flow), [Example 2](https://github.com/lethe-cfd/lethe/wiki/Example-2-:-Taylor%E2%80%90Couette-flow), [Example 3](https://github.com/lethe-cfd/lethe/wiki/Example-3-:-2D-flow-around-a-cylinder), [Example 11](https://github.com/lethe-cfd/lethe/wiki/Exemple-11-:-Heat-transfer-on-Lid-driven-Cavity), [Example 8](https://github.com/lethe-cfd/lethe/wiki/Example-8-:-Transient-flow-around-an-Ahmed-body)
   * `gls_navier_stokes_3d`: [Example 7](https://github.com/lethe-cfd/lethe/wiki/Example-7-:-Periodic-Hills)

 * **GLS Sharp Navier-Stokes**: . Applications of this solver are:
   * `gls_sharp_navier_stokes_2d`: [Example 10](https://github.com/lethe-cfd/lethe/wiki/Exemple-10-:-2D-flow-around-a-cylinder-using-the-sharp-interface-method)

 * **GLS Nitsche Navier-Stokes**: _add link to group articles_. Applications of this solver are:
   * `gls_nitsche_navier_stokes_22`:
   * `gls_nitsche_navier_stokes_23`:
   * `gls_nitsche_navier_stokes_33`:

 * **GD Navier-Stokes**: . Applications of this solver are:
  * `gd_navier_stokes_2d`: see [Example 2](https://github.com/lethe-cfd/lethe/wiki/Example-2-:-Taylor%E2%80%90Couette-flow)

Discrete Element Methods solvers: _add link to group articles_
 * **DEM**: . Applications of this solver are:
   * `dem_2d`: [Example 5](https://github.com/lethe-cfd/lethe/wiki/Example-5-:-Particle-Packing-in-Circle-(Two-dimensional))
   * `dem_3d`: [Example 6](https://github.com/lethe-cfd/lethe/wiki/Example-6-:-Particle-Packing-in-Ball-(Three-dimensional)), [Example 9](https://github.com/lethe-cfd/lethe/wiki/Example-9-:-Rotating-Drum), [Example 13](https://github.com/lethe-cfd/lethe/wiki/Example-13-:-Silo)