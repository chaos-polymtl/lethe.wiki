***

**under construction**

***


This example show the Periodic Hills using Lethe. This example is a benchmark case for computing separated flow. 
More details : https://kbwiki.ercoftac.org/w/index.php?title=UFR_3-30_Description

![bc_periodichills](https://user-images.githubusercontent.com/71884806/97205535-fd27be80-178d-11eb-8102-4637fdb7fd8f.png)


* bc = 0 : Periodic boundary with bc = 1
* bc = 2 : No slip
* bc = 3 : No slip
* bc = 4 : Periodic boundary with bc = 5

The boundary conditions for this benchmark are periodics for x and z directions and no slip for y direction. Boundary conditions for y direction may be a function if a wall law is used instead of no slip. The solver used is "gls_navier_stokes_3d". 

The standard geometry is included in the Lethe code with 6 polynomials designing the curve of the hill. The `type` parameter has to be set to `periodic_hills` and the 5 following parameters in the `grid argument` parameter of the subsection have to be adjusted. 
* Spacing y lines :
 The periodic hills grid is generated with equally spaced horizontal lines or with gradually spaced line which means more lines near upper and lower walls. This parameter may be set in the range from 0 to 1, with 0 meaning equally spaced lines and 1 the maximum of shifting lines.
* alpha :
  While the geometry of the benchmark is fixed, it can be elongated to compare the behaviour of the flow with the slope. Actually, this parameter elongates the slopes of the geometry and the flat region has the same length. This parameter should be set in the range from 0.5 to 3, with 1 has no effect on the geometry.
* repetitions x, repetitions y and repetitions z : To get cells with an aspect ratio different from that of the domain, use different numbers of subdivisions, given by repetition in different coordinate directions. The minimum number of subdivisions in each direction is 1.
  



<pre><code>
#---------------------------------------------------
# Mesh
#---------------------------------------------------
subsection mesh
    set type                       = periodic_hills
    set initial refinement         = 3
    set grid arguments 		   = 1;1;3;3;1
end
</code><pre>