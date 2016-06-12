This page describes general information about how we use the gyroscope, acceleroeter and magnetometer sensors in Dragonfly FCB, there's a [list of references](https://github.com/afconsult-south/dragonfly-fcb/wiki/Sensors#references) at the bottom of the page.

Some basic information about the operational principles of the on-board sensor can be found here: http://www.chrobotics.com/library/sensors-for-estimation

## Axes orientation
The below diagram describes how the sensor and their respective axes are releated to the body frame of the quadcopter. It has been created from a [.dia file in the repository](https://github.com/afconsult-south/dragonfly-fcb/blob/master/doc-latex/images/src/CoordinateFrames.dia).

![](https://github.com/afconsult-south/dragonfly-fcb/blob/master/doc-latex/images/CoordinateFrames.png)

## Sensors
* **Note** in practice, sampling rates are a few percent slower than the nominal values when measured on the DRDY pins with the oscilloscope.

![](https://github.com/afconsult-south/dragonfly-fcb/blob/master/doc-latex/images/FcbSensorHWConfiguration.png)

### Accelero/magneto meter LSM303DLHC
* The ST LSM303DLHC accelerometer-magnetometer combination sensor mounted on the STM32F3-Discovery board. It connects with the MCU via I2C bus nr 1.
* [See this page on StackOverflow](http://stackoverflow.com/questions/19161872/meaning-of-lsb-unit-and-unit-lsb), *In particular:* "There are several things on this MEMS you have to know, but which are not mentioned in the datasheet:
 * The accelerometer's output register is just 12 bits and not 16 bits, so you need to right-shift the value by 4 and multiply it with 0,001 G. Furthermore it's little-endian.
 * The magnetometer's output register is 16 bits, but big-endian. Furthermore the vector order is (X|Z|Y) not (X|Y|Z). To calculate the correct value you need to divide X and Y by 980 gauss⁻¹, while it's 1100 gauss⁻¹ for Z.
 * The temperature sensor works, but it's not calibrated. So you can use it to measure temperature change, but no absolute temperatures. It's also just 12 bits, but big-endian and you have to divide the output by 8 C⁻¹. "
* When the LSM303dlhc manual talks about DRDY1, accelerometer data ready is meant even though never explicitly written.


#### Accelerometer
* Is sampled at 50Hz at the time of writing, but other rates may be configured in the `LSM303DLHC_AccConfig` function.
* The sensor measures _milli g_, but using SI means accelerometer data is converted into _m/s^2_.
* It is calibrated using a Gauss-Newton Least-Squares fit.
* Accelerometer axes orientations were arrived at by monitoring values over the USB-COM port and swinging the STM32F3 card in an arc (a circular trajectory) and observing positive/negative values, while making sure that one axis was pointing towards the center of the circle. This would then give the centripetal force as the acceleration.
* The accelerometer actually measures _force_ and how it's done is well explained in reference [1] at the bottom of this page.

#### Magnetometer
* The Magnetometer has been calibrated to earth's magnetic field according to the US [National Oceanic and Atmospheric Administration](http://www.ngdc.noaa.gov/geomag-web/)'s data for Malmo.
* At the time of writing is sampled at 75Hz, but other values can be configured in the `LSM303DLHC_MagInit` function.

### Gyroscope
* The gyroscope is the L3GD20 sensor mounted on the STM32F3-Discovery board.
* It is sampled at 94.5Hz according to the oscilloscope, the nominal value is 96Hz. Other values may be configured in the `BSP_GYRO_Init` function.
* The full scale reading is set to 500 dps, because 250 dps is a rather slow roll and a wind gust could easily create this roll rate.
* The L3GD20 supports both I2C and SPI communication, but on the STM32F-Discovery board SPI is implemented.
* The native unit on the gyroscope is degrees-per-seconds, but this is converted to radians-per-second in the `l3gd20.c` file.

### Barometer/Altimeter
This barometer will serve as the altimeter, the hardware is the Bosch BMP180. Its [datasheet](http://cdn.sparkfun.com/datasheets/Sensors/Pressure/BMP180.pdf) has been added to ONE.afconsult.com in case the link goes down.
* The altimeter is intended to communicate over I2C bus 2.
* It supports bus speed up to 3.4 Mbit/s but our STM32F3 board only supports up to 1 Mbit/s.
* For power, it wants DC voltage in the range 1.62 -  3.6V
* There is a driver available at GitHub by BoschSensortech: https://github.com/BoschSensortec/BMP180_driver/ which has been added to the codebase.

### Proximity sensor
This is a sonar model [MaxSonar BM1242 ](http://www.maxbotix.com/Ultrasonic_Sensors/I2C_Sensors.htm) by MaxBotix. A copy of its [datasheet](http://www.maxbotix.com/documents/I2CXL-MaxSonar-EZ_Datasheet.pdf) has been added to ONE.afconsult.com in case the link goes down.
* The proximity sensor is intended to communicate over I2C bus 2.

## Calibration
The Accelerometer and Magnetometer is calibrated using a Least Squares Gauss-Newton method to find offsets and scalings that minimise the square of the errors, see ref[3] for implementation, theoretical background and its applicability to our sensors.

## References
* [1] Accelerometer & gyro tutorial: http://www.instructables.com/id/Accelerometer-Gyro-Tutorial/
* [2] Least squares method: [MIT OpenCourseWare calculus lecture](https://www.youtube.com/watch?v=YwZYSTQs-Hk)
* [3] Rolfe Schmidt's implementation of the Gauss-Newton method (with theory): https://chionophilous.wordpress.com/2012/09/01/implementing-the-gauss-newton-algorithm-for-sphere-fitting-1-of-3/
* [4] [en.Wikipedia: Gauss–Newton algorithm](https://en.wikipedia.org/wiki/Gauss%E2%80%93Newton_algorithm)
* [5] MaxBotix [MaxSonar BM1242 datasheet](http://www.maxbotix.com/documents/I2CXL-MaxSonar-EZ_Datasheet.pdf has been added to ONE
* [6] Dragonfly [list of issues for sensors](https://github.com/afconsult-south/dragonfly-fcb/labels/sensors)