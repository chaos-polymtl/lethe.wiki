The documentation for the parameter files is currently under migration to the new [Lethe documentation](https://lethe-cfd.github.io/lethe/parameters/cfd/cfd.html)

 1. [Interface Sharpening](#interface-sharpening)

## Interface Sharpening
This subsection includes parameters related to the interface sharpening in VOF simulations of Lethe. 
<pre><code>
subsection interface sharpening
   set sharpening threshold   = 0.5
   set interface sharpness    = 2
   set sharpening frequency   = 10
end
</code></pre>
* The `sharpening threshold` parameter defines the interface sharpening threshold that represents the mass conservation level. This parameter must be larger than 1 for interface sharpening. Choosing values less than 1 leads to interface smoothing instead of sharpening.
* The `interface sharpness` parameter defines the sharpness of the moving interface (parameter alpha in the interface sharpening model).
* The `sharpening frequency` parameter defines the VOF interface sharpening frequency.