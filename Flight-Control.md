# Control Design
![](https://github.com/afconsult-south/dragonfly-fcb/blob/master/doc-latex/images/ControlDiagram.png)

Both classical and parallell PID controller forms have been discretized (using Euler backward-difference) and implemented with:
* Set-point weighting for P and D parts
* Internal actuator model with saturation levels
* Back-calculation anti-windup scheme
* Gain-limiting of D part

http://www.control.lth.se/Education/EngineeringProgram/FRTN01/course-material-2015.html

See the documentation for more details.

# Kalman State Estimation
A standard Kalman filter has been implemented to estimate the attitude/orientation of the UAV. In order to estimate each angle, it fuses data from accelerometer, gyroscope and magnetometer with a prediction model to obtain a much better indication of the system states. Internally, it uses a slowly-changing bias state to account for the gyroscope bias drift. The real-time implementation has been performed in such a way that it is event-driven where the different parts of the filter is triggered when new sensor data is available and "fresh" or when a periodic time-event occurs.

See the documentation for more details.

# Motor Control
The control algotihms outputs are considered in terms of forces and moments around the quadrotor CoG. Using datasheet information from the motor and propeller provider, the following maps between thrust force and motor signal values  x=[0, 65535] has been performed. Similar mapping has also been done for the rotor drag torque based on aerodynamic theory equations. These mapping could be further improved if a lab setup was done where we could measure rotor thrust force, torque, rpm and motor signal value.

Linear thrust (T) fit: `T(x) = 0.0001768 * x` <br>
Linear drag torque (Q) approx. equation: `Q(x) = 0.000001748 * R_prop * x` <br>
Propeller radius `R_prop = 13.97 cm`

![](http://s12.postimg.org/k1wh7zsgt/thrustfit.png)