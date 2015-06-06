This is where I keep notes about DragonFly development.

## To Do

## Hardware
### L3GD20 Gyroscope
* `L3GD20_ReadXYZAngRate` seems to check MSB/LSB convention with each read, this should be possible to optimise away as this should be set at start time. Consequently we save communications time.
* **ISSUE** See `stm32f3_discovery_gyroscope.c:122    L3GD20_InitStructure.Endianness = L3GD20_BLE_LSB`, yet when stepping through the driver with the debugger, the endianness result is `L3GD20_BLE_MSB`.
* In the [Gyroscope Document](https://one.afconsult.com/projects/38671/Documents/Embedded/Flight%20Control%20Board/HW%20Documentation/L3GD20%20Gyroscope.pdf) there is a page 15/44 where the orientation of the x, y and z axes are made clear. In our case:
 * the y axis longitudinally points in the direction of the USB contacts
 * the x axis points laterally parallell to the board in the direction of the black button
 * z axis vertically upwards.
* Although the gyroscope circuit supports both I2C and SPI communications, the `stm32f3_discovery.c` file appears to initiate SPI communication only.
* The sensitivity is set in DPS (degrees per second) - convert into radians??

## Tools, Tips & Tricks
### git
* `git update-index --chmod=-x FILENAME` remove executable permissions in cygwin

## To Read
* Quadcopter Flight Theory, [Tomasso Bresciani's document (LTH)](http://www.control.lth.se/documents/2008/5823.pdf)
* Good lecture: [Online Graphics Transforms 2: Homogeneous Coordinates](https://www.youtube.com/watch?v=KSWiEtDsBCk) from UCBerkeley Youtube Channel.
* [Computer Vision:
Algorithms and Applications (R.Szeliski)](http://szeliski.org/Book/drafts/SzeliskiBook_20100903_draft.pdf)