This is where I keep notes about DragonFly development.

## To Do
* Select the "navigation" camera perhaps from this one: https://pixhawk.org/modules/px4flow
 * Find out whether our STM32F3 accelerometer sensor is accurate enought to actually use for speed estimates.
* Magnetometer & accelerometer LSM303DLHC
 * DRDY (Data Ready) interrupt on GPIO PE2 (user manual UM1570 page 27/36)
 * Magnetometer
 * an example: https://my.st.com/public/STe2ecommunities/mcu/Lists/STM32Discovery/Attachments/10198/main.c
 * See this [AN3192 application note for the magnetometer](https://www.pololu.com/file/0J434/LSM303DLH-compass-app-note.pdf)
 * When the LSM303dlhc manual talks about DRDY1, accelerometer data ready is meant even though never explicitly written.
 * Make accelerometer config prettier, like magnetometer.
* Gyro 
 * Apparently BSP_GYRO_GetXYZ has to be called from ''both'' the ISR and the looping thread in order for the DRDY interrupt to be triggered at the 95Hz rate. So it seems that BSP is probably broken somewhere.
 * Reset the gyroscope upon boot of FCB.
  * For instance if the USB cable is attached, the code uploaded power remains on and the gyroscope doesn't reset and code doesn't work.
 * Figure out why it isn't possible to read the gyro from the ISR when no FreeRTOS scheduler is launched. This is odd and should work just fine.
* http://stackoverflow.com/questions/19161872/meaning-of-lsb-unit-and-unit-lsb "There are several things on this MEMS you have to know, but which are not mentioned in the datasheet:
 * The accelerometer's output register is just 12 bits and not 16 bits, so you need to right-shift the value by 4 and multiply it with 0,001 G. Furthermore it's little-endian.
 * The magnetometer's output register is 16 bits, but big-endian. Furthermore the vector order is (X|Z|Y) not (X|Y|Z). To calculate the correct value you need to devide X and Y by 980 gauss⁻¹, while it's 1100 gauss⁻¹ for Z.
 * The temperature sensor works, but it's not calibrated. So you can use it to measure temperature change, but no absolute temperatures. It's also just 12 bits, but big-endian and you have to devide the output by 8 C⁻¹. "



## Theory
* A Kalman filter provides an estimated state from measurements, in cases where the state is not directly observable.

## Hardware
### L3GD20 Gyroscope
* We set the full scale setting to 500 dps, because 250 dps is a rather slow roll and a wind gust could easily create this roll rate.
* `L3GD20_ReadXYZAngRate` seems to check MSB/LSB convention with each read, this should be possible to optimise away as this should be set at start time. Consequently we save communications time.
* In the [Gyroscope Document](https://one.afconsult.com/projects/38671/Documents/Embedded/Flight%20Control%20Board/HW%20Documentation/L3GD20%20Gyroscope.pdf) there is a page 15/44 where the orientation of the x, y and z axes are made clear. In our case:
 * the y axis longitudinally points in the direction of the USB contacts
 * the x axis points laterally parallell to the board in the direction of the black button
 * z axis vertically upwards.
* Although the gyroscope circuit supports both I2C and SPI communications, the `stm32f3_discovery.c` file appears to initiate SPI communication only.
* The sensitivity is set in DPS (degrees per second) - convert into radians??

## Tools, Tips & Tricks
Look [here](ToolTipsTricks).

## To Read
* Flight Dynamics by Stengel @ Princeton: [lecture 9](http://www.princeton.edu/~stengel/MAE331Lecture9.pdf) and lecture 8.
* Quadcopter Flight Theory, [Tomasso Bresciani's document (LTH)](http://www.control.lth.se/documents/2008/5823.pdf)
* Good lecture: [Online Graphics Transforms 2: Homogeneous Coordinates](https://www.youtube.com/watch?v=KSWiEtDsBCk) from UCBerkeley Youtube Channel.
* [Computer Vision:
Algorithms and Applications (R.Szeliski)](http://szeliski.org/Book/drafts/SzeliskiBook_20100903_draft.pdf)
* Kalman Filters:
 * http://greg.czerniak.info/guides/kalman1/
 * http://interactive-matter.eu/blog/2009/12/18/filtering-sensor-data-with-a-kalman-filter/
 * http://www.cl.cam.ac.uk/~rmf25/papers/Understanding%20the%20Basis%20of%20the%20Kalman%20Filter.pdf _done_