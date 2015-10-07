This page describes general information about how we use the gyroscope, acceleroeter and magnetometer sensors in Dragonfly FCB.

The below diagram describes how the sensor and their respective axes are releated to the body frame of the quadcopter. It has been created from a [.dia file in the repository](https://github.com/afconsult-south/dragonfly-fcb/blob/master/doc-latex/images/src/CoordinateFrames.dia).

![](https://github.com/afconsult-south/dragonfly-fcb/blob/master/doc-latex/images/CoordinateFrames.png)

## Accelerometer
* Is part of the ST LSM303DLHC accelerometer-magnetometer combination sensor.
* Is sampled at 50Hz at the time of writing, but other rates may be configured in the `LSM303DLHC_AccConfig` function.

## Magnetometer
* Is part of the ST LSM303DLHC accelerometer-magnetometer combination sensor.
* The Magnetometer has been calibrated to earth's magnetic field according to the US [National Oceanic and Atmospheric Administration](http://www.ngdc.noaa.gov/geomag-web/)'s data for Malmo.
* At the time of writing is sampled at 75Hz, but other values can be configured in the `LSM303DLHC_MagInit` function.

## References
* Accelerometer & gyro tutorial: http://www.instructables.com/id/Accelerometer-Gyro-Tutorial/