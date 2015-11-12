# Cordinate system representation
The coordinate system for the aircraft is specified in accordance with international aerospace standards DIN 9300 (adopted as ISO 1151–2:1985) where the axes point in the North-East-Down (NED) directions.

* X axis: North/forward direction
* Y axis: East/right direction
* Z axis: Down direction 

![](http://www.chrobotics.com/wp-content/uploads/2012/11/Inertial-Frame.png)

## World frame coordinate system
The world frame coordinate system is the ground-fixed coordinate system. Its origin point is located at the quadrotor take-off location.

## Body frame coordinate system
The body fram coordinate system follows the aircraft body orientation. Its origin point is located in the aircraft center of gravity (CoG). How the axes are defined for the Dragonfly quadrotor is shown by the image below (viewed from above).

![](http://s30.postimg.org/rfd5nuz2p/dragonfly_bodyframecoord.png)

## Coordinate system transformations
Transformations of quantities such as position, speed, rotation angles etc. between the two coordinate frames can be represented in a number of ways. A common method is to represent the attitude of the quadrotor with _Euler Angles_ and using the _Direction Cosine Matrix_ to go from one coordinate fram to another.

![](http://www.chrobotics.com/wp-content/uploads/2012/11/BodyFrame.png)
 
_TODO_ Write about Euler angles, Direction Cosine Matrix, quaternions etc etc.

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
* **Rotor thrust force actuation:** Each rotors' thrust force will be mainly directed along the body z axis (negative direction since z points down). Depending on flight mode and rotor properties, small portions of the thrust may be directed in the other directions due to phenomenom as blade flapping and flexing etc.
* **Gravity:** Will point along the positive world-frame z axis. So in the body-frame, it will have components along all of its three axes depending on aircraft orientation.
* **Aerodynamic drag force:** This force acts in the opposite direction of the aircraft air velocity vector depending on wind and air speed. May be seen as a source of disturbance to flight.
* **Aerodynamic rotor drag:** Similar to above, the rotors are exposed to drag force opposite to the aircraft air velocity vector.

### Roll moments
* **Roll moment actuation:** The motors produce a roll moment (around the x axis) by distributing their individual thrust around the x axis. This depends on the motors' respective thrust force and their distance from the x axis.
* **Propeller gyro effect:** When rotating around the y axis, propeller gyro effect creates a temporary moment due to conservation of angular momentum.

### Pitch moments
* **Pitch moment actuation:** The motors produce a pitch moment (around the y axis) by distributing their individual thrust around the y axis. This depends on the motors' respective thrust force and their distance from the y axis.
* **Propeller gyro effect:** When rotating around the y axis, propeller gyro effect creates a temporary moment due to conservation of angular momentum.

### Yaw moments
* **Yaw moment actuation:** The motors produce a yaw moment (around the z axis) by distributing their individual thrust around the z axis. Depending on the motor rotation direction (clockwise or counter-clockwise), a yaw moment is produced in the opposite direction of the motor rotation direction. This effect is reliant on the rotor drag force as it rotates in the air around the motor axis.
* **Motor inertial counter-torque:** During when the motor changes speed, the motor experiences a temporary counter torque.

## System actuation
Below, the motor actuation of the quadrotor UAV is described. Mi indicates the speed of motor i (i=1,2,3,4) and L is the motor arm length from the quadrotor center of gravity (CoG). Note that the arms are oriented in a 45 degree offset from the coordinate system axes (cos(45deg)=sin(45deg)=1/SQRT(2)). B and D are thrust and drag torque coefficients determined by motor/propeller data sheets or by experiment.

### Thrust Force
The thrust force is produced by increasing the speed of all four motors simultaneously.

`THRUST = B*(M1 + M2 + M3 + M4)`

## Rolling moment actuation
A roll moment is produced by increasing/decreasing motor speed of motors on the opposite sides of the body x axis.

`ROLL = B*L*(-M1 + M2 + M3 - M4)/SQRT(2)`

## Pitch moment actuation
A pitch moment is produced by increasing/decreasing motor speed of motors on the opposite sides of the body y axis.

`PITCH = B*L*(M1 + M2 - M3 - M4)/SQRT(2)`

## Yaw moment actuation
A yaw moment is produced by increasing/decreasing motor speed of motors with different rotational directions. Remember that the positive yaw moment direction is defined around the body-frame z axis, which points down.

`YAW = D*(M1 - M2 + M3 - M4)`

# Litterature:
* CHRobotics: http://www.chrobotics.com/library/understanding-euler-angles
* Stengel, lectures 8 and 9: http://www.princeton.edu/~stengel/MAE331Lectures.html