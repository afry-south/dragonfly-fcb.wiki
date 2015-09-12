# Control Design
![](https://github.com/afconsult-south/dragonfly-fcb/blob/master/doc-latex/images/ControlDiagram.png)

Information on PID control and discretization can be found here: http://www.control.lth.se/Education/EngineeringProgram/FRTN01/course-material-2015.html

# Kalman State Estimation
* http://www.linushelgesson.se/2012/04/pitch-and-roll-estimating-kalman-filter-for-stabilizing-quadrocopters/

# Motor Control
The control algotihms outputs are considered in terms of forces and moments around the quadrotor CoG. Using datasheet information from the motor and propeller provider, the following maps between thrust force and motor signal values  x=[0, 65535] has been performed. Similar mapping has also been done for the rotor drag torque based on aerodynamic theory equations. These mapping could be further improved if a lab setup was done where we could measure rotor thrust force, torque, rpm and motor signal value.

Linear thrust (T) fit: `T(x) = 0.0001768 * x` <br>
Linear drag torque (Q) approx. equation: `Q(x) = 0.000001748 * R_prop * x` <br>
Propeller radius `R_prop = 13.97 cm`

![](http://s12.postimg.org/k1wh7zsgt/thrustfit.png)