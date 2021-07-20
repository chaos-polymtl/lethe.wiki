A viscous fluid lays between two parallel plates: one fixed and insulated, and the other moving and heated. The velocity profile and the temperature evolution are simulated. The parameter file used is `warming_up_viscous_fluid.prm`.

The following schematic describes the simulation.

<img src="./images/example_ht_warming/warming_scheme.png" width="800">

* bc = 0 : no slip and thermal insulation boundary condition
* bc = 1 : flow in the y-direction (v=2) and heating at Tw


## Parameter file

Coarse mesh: characteristic time for heat transfer phenomena are much greater than the one for fluid dynamics,

Si les deux plaques sont fixes = pas de dissipation visqueuse.

The simulation is launched in the same folder as the `.prm` file, using the gls_navier_stokes_2d solver. It takes only about 5 seconds with one cpu:

```
../../exe/bin/gls_navier_stokes_2d warming_up_viscous_fluid.prm
```

## Results


Error with regards to the analytical solution:

## Bonus

The viscous dissipation can be disabled physically, if the two plates remained fixed (`v=0`), or numerically with `set viscous dissipation = false`. Both cases give the same results shown below.

Here the maximum temperature of 