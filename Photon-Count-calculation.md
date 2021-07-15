In this example, photon counts calculation for a single radioactive particle that emits gamma-ray has been performed. We perform the calculations for a set of given positions inside a cylindrical tank using a Monte-Carlo technique. The Monte-Carlo calculation generates the estimated counts with respect to a detector for each particle’s position inside the vessel. The geometry of the vessel and the detector is illustrated below:

<img src="./images/rpt3.png" width="300">

## Parameter file
In the subsection “rpt parameters”, we define a set of positions inside the reactor. Using “particle positions file” option we specify the file’s name that Lethe uses as input to determine the particle’s positions. In this example we use 106 iterations for the Monte-Carlo simulation. “Monte-Carlo iteration” option defines the number of traced gamma-rays from each particle position to the detector within the defined solid angle. If the user is interested in exporting the photon count number in the format of a .csv file, the “export counts” option should be set to true. 


