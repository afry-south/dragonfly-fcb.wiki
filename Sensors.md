This page describes general information about how we use the gyroscope, acceleroeter and magnetometer sensors in Dragonfly FCB, there's a [list of references](https://github.com/afconsult-south/dragonfly-fcb/wiki/Sensors#references) at the bottom of the page.

The below diagram describes how the sensor and their respective axes are releated to the body frame of the quadcopter. It has been created from a [.dia file in the repository](https://github.com/afconsult-south/dragonfly-fcb/blob/master/doc-latex/images/src/CoordinateFrames.dia).

![](https://github.com/afconsult-south/dragonfly-fcb/blob/master/doc-latex/images/CoordinateFrames.png)

## Sensors
* **Note** in practice, sampling rates are a few percent slower than the nominal values when measured on the DRDY pins with the oscilloscope.

### Accelerometer
* Is part of the ST LSM303DLHC accelerometer-magnetometer combination sensor mounted on the STM32F3-Discovery board.
* Is sampled at 50Hz at the time of writing, but other rates may be configured in the `LSM303DLHC_AccConfig` function.

### Magnetometer
* Is part of the ST LSM303DLHC accelerometer-magnetometer combination sensor, same as accelerometer (see above).
* The Magnetometer has been calibrated to earth's magnetic field according to the US [National Oceanic and Atmospheric Administration](http://www.ngdc.noaa.gov/geomag-web/)'s data for Malmo.
* At the time of writing is sampled at 75Hz, but other values can be configured in the `LSM303DLHC_MagInit` function.

### Gyroscope
* The gyroscope is the L3GD20 sensor mounted on the STM32F3-Discovery board.
* It is sampled at 94.5Hz according to the oscilloscope, the nominal value is 96Hz. Other values may be configured in the `BSP_GYRO_Init` function.

## Calibration
The Accelerometer and Magnetometer is calibrated using a Least Squares Gauss-Newton method to find offsets and scalings that minimise the square of the errors, see ref[3] for implementation, theoretical background and its applicability to our sensors.

## References
* [1] Accelerometer & gyro tutorial: http://www.instructables.com/id/Accelerometer-Gyro-Tutorial/
* [2] Least squares method: [MIT OpenCourseWare calculus lecture](https://www.youtube.com/watch?v=YwZYSTQs-Hk)
* [3] Rolfe Schmidt's implementation of the Gauss-Newton method (with theory): https://chionophilous.wordpress.com/2012/09/01/implementing-the-gauss-newton-algorithm-for-sphere-fitting-1-of-3/
* [4] [en.Wikipedia: Gauss–Newton algorithm](https://en.wikipedia.org/wiki/Gauss%E2%80%93Newton_algorithm)