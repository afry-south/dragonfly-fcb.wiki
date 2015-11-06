This page lists the used MCU I/O pins STM32F303VC and their respective function. This is done so that future development does not pins that are already in use by other functionality. Also see Table 6 in ST document UM1570 User Manual for STM32F3 Discovery, Doc ID 023594 Rev 3.

### PORT A
| port | Internal/External |  Description |
|------|-------------------|--------------| 
| PA.00 | | USER pushbutton |
| PA.05 | |SPI1_SCK (L3GD20 Gyroscope) |

 * PA.04 SPI1_NSS (L3GD20 Gyroscope)
 * PA.06 SPI1_MISO (L3GD20 Gyroscope)
 * PA.07 SPI1_MOSI (L3GD20 Gyroscope)
 * PA.09 I2C2 SCL (BMP180 barometer comms)
 * PA.10 I2C2 SDA (BMP180 barometer comms)
 * PA.11 USBDM
 * PA.12 USBDP
 * PA.13 SWDAT
 * PA.14 SWCLK

### PORT B
 * PB.03 TRACESWO
 * PB.04 TIM3_CH1 (Receiver PWM input)
 * PB.05 TIM3_CH2 (Receiver PWM input)
 * PB.06 I2C1_SCL (LSM303 Accelerometer/Magnetometer)
 * PB.07 I2C1_SDA (LSM303 Accelerometer/Magnetometer)
 * PB.12 SPI2_NSS (SPI-2_NNN: communication with FMS)
 * PB.13 SPI2_SCK ditto
 * PB.14 SPI2_MISO ditto
 * PB.15 SPI2_MOSI ditto

### PORT C
 * PC.14 OSC32_IN
 * PC.15 OSC32_OUT

### PORT D
 * PD.03 TIM2_CH1 (Receiver PWM input)
 * PD.04 TIM2_CH2 (Receiver PWM input)
 * PD.06 TIM2_CH4 (Receiver PWM input)
 * PD.07 TIM2_CH3 (Receiver PWM input)
 * PD.09 Accelerometer value reading duration measurable when `FCB_ACCMAG_DEBUG` is defined in `fcb_accelerometer_magnetometer.h`
 * PD.11 Ditto for accelerometer (same define) 
 * PD.12 TIM4_CH1 (ESC/Motor PWM output)
 * PD.13 TIM4_CH2 (ESC/Motor PWM output)
 * PD.14 TIM4_CH3 (ESC/Motor PWM output)
 * PD.15 TIM4_CH4 (ESC/Motor PWM output)

### PORT E
 * PE.00 L3GD20 INT1 (Interrupt 1)
 * PE.01 L3GD20 DRDY/INT2 (Data ready/interrupt 2)
 * PE.02 LSM303DLHC DRDY (Magnetometer data ready)
 * PE.03 L3GD20 CS_I2C/SPI (Chip select I2C/SPI)
 * PE.04 LSM303DLHC INT1 (Accelerometer DRDY)
 * PE.05 LSM303DLHC INT2 (Interrupt 2)
 * PE.08 LD4 (BLUE LED)
 * PE.09 LD3 (RED LED)
 * PE.10 LD5 (ORANGE LED)
 * PE.11 LD7 (GREEN LED)
 * PE.12 LD9 (BLUE LED)
 * PE.13 LD10 (RED LED)
 * PE.14 LD8 (ORANGE LED)
 * PE.15 LD6 (GREEN LED)