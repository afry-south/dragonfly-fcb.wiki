# Daniels notes

## Misc
* Calculate Moment of inertia (approx.) and Mass of quadrotor UAV. Could these be identified online somehow? Or determined by experiment?
* Make number of motors, location of motors etc. configurable.
* Automatic identification of thrust, drag moment etc.
* Uses of DMA to set/read PWM?
* Investigate motor and ESC:s. Check how input signals relate to 3-phase sinusoid output. Make a DC motor model (first order, use motor KV value, Jr inertia of motor+propeller etc) and calculate time constant. Set up an optical rpm sensor (led lamp+photoresistor) and check the rpm on oscilloscope (2 pulses per revolution if measured through propeller disc).
* Risk analysis, functional safety analysis - classification (SIL?)
* On-board IT security analysis. Radio transmission security.
* Fault detection and handling
* Scilab + XCos simulator (also used for HIL?). Simulate disturbances, motor unbalance etc.
* Use low power mode / sleep mode in main loop to save MCU power? (Peripheral must be kept running and system must be able to wake up from any interrupt source)
* Represent orientation with quaternions
* Should we order some more spare parts? Motors, propellers, ESC:s, boards?
* Experiment setup to evaluate sensors. We need constant rotational velocity (DC motor and perhaps rotational velocity sensor/optical sensor) to check gyroscope.

## Future ideas and plans
* Online identification of thrust and drag coefficients (using sensor readings/estimation)
* Extended Kalman filter or other non-linear estimation could improve upon the Linear Kalman filter
* Flight logging (probably needs an external memory) -> Visualize performed flight in PC app. Done by Linux board?
* Flash writing stalls CPU if executed from flash. Run such code from RAM.
* Way ahead, it might be fun to replace the Discovery board with a self-designed PCB where sensors, I/O connectors etc could be chosen with care.
* Build our own ESC:s to drive the motors (analog circuits? FPGA?). Could build one single ESC board to control all four motors?
* USB: If CDC is deemed to slow, perhaps use other class such as HID
* mp3-player and speaker to give audio feedback to user?
* Voice recognition. Command the UAV with voice commands.
* GSM/3G/4G modem on UAV? IoT!
* Flying 4G-WiFi router?!
* Get the augmented reality up and running (API Dragonfly<->Unity graphic)

## Control theory methods
### State estimation
* Kalman various setups
* Extended Kalman, Sigma-Point Kalman, Unscented Kalman
* Kalman filter using DCM propagation
* True multi-sensor sensor fusion based on Kalman proof
* Complementary filter

### Control
* PID various setups
* Linear feedback control
* Use of pre-filter, lead-lag-filter, feed-forward disturbance compensation
* Feedback Linearization
* Lyaponov Control
* LQG
* Sliding mode
* Backstepping
* (Non-linear) Model Predictive Control (MPC)
* Adaptive Control - fine tune control parameters online depending on flight. Would be awesome!
* Autotuning with step responses at quadcopter startup.

### Controlled states
* Control DCM matrix (recalculate setpoints to reference DCM). One control signal for each matrix elements.
* Control of attitude with quaternions

# Adams notes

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