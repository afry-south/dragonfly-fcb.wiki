# Cordinate system representation
The coordinate system for the aircraft is specified in accordance with international aerospace standards (DIN 9300 and ISO 1151–2:1985) where the axes point in the North-East-Down (NED) directions.

* X axis: North/forward direction
* Y axis: East/right direction
* Z axis: Down direction 

![](http://www.chrobotics.com/wp-content/uploads/2012/11/Inertial-Frame.png)

## World frame coordinate system
The world frame coordinate system is the ground-fixed coordinate system. Its origin point is located at the quadrotor take-off location.

## Body frame coordinate system
The body fram coordinate system follows the aircraft body orientation. Its origin point is located in the aircraft center of gravity (CoG). How the axes are defined for the Dragonfly quadrotor is shown by the image below.

![](http://s30.postimg.org/rfd5nuz2p/dragonfly_bodyframecoord.png)

## Coordinate system transformations
Transformations of quantities such as position, speed, rotation angles etc. between the two coordinate frames can be represented in a number of ways. A common method is to represent the attitude of the quadrotor with _Euler Angles_ and using the _Direction Cosine Matrix_ to go from one coordinate fram to another.

![](http://www.chrobotics.com/wp-content/uploads/2012/11/BodyFrame.png)
 
Euler angles, Direction Cosine Matrix, quaternions etc etc.

# Dynamical quadrotor model

## Physical properties of quadrotor UAV
* Total mass, M [kg]
* Moment of Inertia around body-frame X-axis, Ixx [kg*m]
* Moment of Inertia around body-frame Y-axis, Iyy [kg*m]
* Moment of Inertia around body-frame Z-axis, Izz [kg*m]

## Aircraft equations of motions
* u, v, w linear velocity along each axis in body frame coordinate system
* p, q, r rotational velocity around each axis in body frame coordinate system
* Fx, Fy, Fz forces along each axis in body frame coordinate system
* Tx, Ty, Tz moments/torques around each axis in body frame coordinate system
* dot above variable indicated time derivative. For instance, u_dot is the linear acceleration along the body frame x-axis since the time derivative of velocity is acceleration

![](http://s2.postimg.org/ed3y7369l/Aircraft_Eq.png)

### Forces
The forces in the body-frame dynamical model Fx, Fy and Fz can be summarized as follows:
* **Fx:** Aerodynamic drag on the aircraft frame and horizontal forces of the rotors. These are disturbances and in close-to-hover flight in non-windy environments, these will be quite small. Also, the gravity vector may have a component in the x direction depending on the aircraft orientation.
* **Fy:** Same as Fx, but along the y axis.
* **Fz:** The main rotor thrust force will be applied along the body-frame z axis. Also some disturbances from other sources mentioned for Fx and Fy. In level flight (world and body-frame z axes coincide) the gravity vector will be completely along this axis.

### Moments
* Tx: 
* Ty: 
* Tz: 

# Litterature:
* CHRobotics: http://www.chrobotics.com/library/understanding-euler-angles
* Stengel, lectures 8 and 9: http://www.princeton.edu/~stengel/MAE331Lectures.html