In this example, ...

## Parameter file
In the subsection “rpt parameters”, we define a set of positions inside the reactor. Common parameters for the RPT simulation are described as follows : 
* `particle positions file` : Filename of the text file with a set of positions inside the reactor (.particle) <br>
   <b>Required header</b> : particle_positions_x particle_positions_y particle_positions_z
* `verbosity` : Enable to show photon counts numbers results in realtime in terminal
* `export counts` : Enable to export photon counts numbers in .csv od .dat file
* `counts file` : Filename of export counts file (.csv or .dat)
* `monte carlo iteration` : Defines the number of traced gamma-rays from each particle position to the detector within the defined solid angle
* `random number seed` : Seed number for the random number generator, using a particular number allows to run the same series of numbers
* `reactor radius` : Radius of the reactor vessel (cylinder only)
* `peak-to-total ratio` : The proportion of the events appearing in the full energy peak to the total number of events (model parameter)
* `sampling time` : Sampling time of detector(s) (model parameter)
* `dead time` : Dead time of the detector per accepted pulse (model parameter)
* `activity` : Activity of the tracer (model parameter)
* `gamma-rays emitted` : Number of gamma-rays emitted by each disintegration (model parameter)
* `attenuation coefficient reactor` : Total linear attenuation coefficient of the medium, reactor wall and air (model parameter)
* `attenuation coefficient detector` : Total linear attenuation coefficient of the detector (model parameter)

Note : verbosity MUST be quiet since NOMAD get the cost function value in terminal for its MADS algorithm.
<pre><code># --------------------------------------------------
# RPT Monte Carlo technique
#---------------------------------------------------
subsection rpt parameters
    set particle positions file          = real_positions.particle
    set verbosity                        = quiet
    set export counts                    = true
    set counts file                      = run.csv
    set monte carlo iteration            = 10000
    set random number seed               = 0
    set reactor radius       		 = 0.1
    set peak-to-total ratio  		 = 0.4
    set sampling time        		 = 1
    set gamma-rays emitted        	 = 2
    set attenuation coefficient detector = 21.477
    set dead time       		 = 1e-5
    set activity  			 = 2e6
    set attenuation coefficient reactor  = 10
end
</pre></code>

* `tuning` : Enable to tuning parameters with NOMAD through showing the cost function in terminal 
* `cost function type` : Type of cost function to evaluate 
* `experimental data file` : Filename of the text file with experimental/artificial counts (.experimental)

<pre><code># --------------------------------------------------
# Initial value of parameters for tuning
#---------------------------------------------------
subsection parameter tuning
	set tuning                           = true
	set cost function type               = larachi
	set experimental data file           = noisy_counts.experimental
end
</pre></code>

In the subsection “detector parameters”, we specify the file that contains the position of the detector face center and the position of a point inside the detector on its axis. In this example, the detector face center position is [0.15, 0, 0.08] and [0.17, 0, 0.08] is another point on the detector’s axis. The parameters for detectors are described as follows : 

* `detector positions file` : Filename of the text file with positions of detector(s) (.detector)<br>
   <b>Required header</b> : face_positions_x face_positions_y face_positions_z middle_positions_x middle_positions_y middle_positions_z
* `radius` : Radius of detector(s) (all detectors must have the same dimensions)
* `length` : Length of detector(s) (all detectors must have the same dimensions)

<pre><code>#---------------------------------------------------
# Detector parameters
#---------------------------------------------------
    set detector positions file          = positions.detector
    set radius       			 = 0.0381 
    set length                           = 0.0762
end
</pre></code>

## READ ME file
To use NOMAD with the rpt_3d application you need to :
- Modify the paths in script "rpt_nomad_lethe.py"
- Modify the initial guess of parameters and number of black box evaluations 
  for NOMAD in "param_nomad.txt"
- Run NOMAD with its parameter file with => /path/to/NOMAD/ param_nomad.txt

How it works :
- NOMAD will execute the Python script which in provided by the 
  "param_nomad.txt" file.
- The Python script "rpt_nomad_lethe.py" proceeds the values of parameters to 
  tune gave by NOMAD, modifies the parameter file for Lethe and runs the rpt_3d 
  application.
- rpt_3d of Lethe executes the Monte Carlo ray model and calculates a cost 
  function which is got by NOMAD
- NOMAD executes its MADS algorithm and generates new set of parameters until a 
  criteria

Note :
Two files are not used in the example execution but are still provided in the 
current directory. "noisy_positions.particle" keeps track of the positions used 
to generate noisy_counts.experimental and "real_counts.experimental" are results
 of articifial data with no noise with 10 000 000 MC iterations.


## Results
...
