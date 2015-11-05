This is where I keep notes about DragonFly development.

## To Do
* Issue 119 Move the state estimation code from the `FLIGHT_CTRL` thread to the `tFcbSensors` thread.
 * move mutexes from protecting sensor values to protecting the states.
 * update threads diagram in .tex document (wiki?)
* Issue 119 test pitch & roll estimation with the tipping jig.
* Power & I2C comms bus for altimeter and 
 * ditto for sonar sonar (same bus)


## Hardware
### Interrupts
 * [Powerpoint presentation about interrupts in Cortex M4](http://homepage.cem.itesm.mx/carbajal/Microcontrollers/SLIDES/Interrupts.pdf)

## Tools, Tips & Tricks
Look [here](ToolTipsTricks) for the wiki page

## To Read
* http://biorobotics.ri.cmu.edu/papers/sbp_papers/integrated3/kleeman_kalman_basics.pdf
* Flight Dynamics by Stengel @ Princeton: [lecture 9](http://www.princeton.edu/~stengel/MAE331Lecture9.pdf) and lecture 8.
* Quadcopter Flight Theory, [Tomasso Bresciani's document (LTH)](http://www.control.lth.se/documents/2008/5823.pdf)
* Good lecture: [Online Graphics Transforms 2: Homogeneous Coordinates](https://www.youtube.com/watch?v=KSWiEtDsBCk) from UCBerkeley Youtube Channel.
* [Computer Vision:
Algorithms and Applications (R.Szeliski)](http://szeliski.org/Book/drafts/SzeliskiBook_20100903_draft.pdf)
* Kalman Filters:
 * http://greg.czerniak.info/guides/kalman1/
 * http://interactive-matter.eu/blog/2009/12/18/filtering-sensor-data-with-a-kalman-filter/
 * http://www.cl.cam.ac.uk/~rmf25/papers/Understanding%20the%20Basis%20of%20the%20Kalman%20Filter.pdf _done_