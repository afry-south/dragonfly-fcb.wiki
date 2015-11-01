This is where I keep notes about DragonFly development.

## To Do
* Select the "navigation" camera perhaps from this one: https://pixhawk.org/modules/px4flow
 * Find out whether our STM32F3 accelerometer sensor is accurate enough to actually use for speed estimates.
* Magnetometer & accelerometer LSM303DLHC
 * DRDY (Data Ready) interrupt on GPIO PE2 (user manual UM1570 page 27/36)
 * Magnetometer
 * an example: https://my.st.com/public/STe2ecommunities/mcu/Lists/STM32Discovery/Attachments/10198/main.c
 * See this [AN3192 application note for the magnetometer](https://www.pololu.com/file/0J434/LSM303DLH-compass-app-note.pdf)

## Theory
* A Kalman filter provides an estimated state from measurements, in cases where the state is not directly observable.

## Hardware
### Interrupts
 * [Powerpoint presentation about interrupts in Cortex M4](http://homepage.cem.itesm.mx/carbajal/Microcontrollers/SLIDES/Interrupts.pdf)

### L3GD20 Gyroscope
* We set the full scale setting to 500 dps, because 250 dps is a rather slow roll and a wind gust could easily create this roll rate.
* Although the gyroscope circuit supports both I2C and SPI communications, the `stm32f3_discovery.c` file appears to initiate SPI communication only.
* The sensitivity is set in DPS (degrees per second) - convert into radians??

## Tools, Tips & Tricks
* [floating point converter](http://www.h-schmidt.net/FloatConverter/IEEE754.html)

Look [here](ToolTipsTricks).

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