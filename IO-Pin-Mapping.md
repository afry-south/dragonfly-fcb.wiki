This page lists the used MCU I/O pins STM32F303VC and their respective function. This is done so that future development does not pins that are already in use by other functionality. Also see Table 6 in ST document UM1570 User Manual for STM32F3 Discovery, Doc ID 023594 Rev 3.

* **int = internal** means that the GPIO pin function is used by software but that the pin doesn't need an external connection because it's already wired on the STM32F3 board to something.
* **ext = external** means that the GPIO pin function is wired to an external unit.

### PORT A
| port  | Int/Ext |  Description |
|-------|---------|--------------| 
| PA.00 | int     | USER pushbutton |
| PA.01 | ext     | General IO |
| PA.02 | ext     | USART2_TX |
| PA.03 | ext     | USART2_RX |
| PA.04 | int     | SPI1_NSS (L3GD20 Gyroscope) |
| PA.05 | int     | SPI1_SCK (L3GD20 Gyroscope) |
| PA.06 | int     | SPI1_MISO (L3GD20 Gyroscope) |
| PA.07 | int     |SPI1_MOSI (L3GD20 Gyroscope) |
| PA.09 | ext     |I2C2 SCL (BMP180 barometer comms) |
| PA.10 | ext     |I2C2 SDA (BMP180 barometer comms) |
| PA.11 | int     | USBDM |
| PA.12 | int     | USBDP |
| PA.13 | int     | SWDAT |
| PA.14 | int     | SWCLK |
| PA.15 | ext | SPI3_NSS |

### PORT B
| port  | Int/Ext |  Description |
|-------|---------|--------------| 
| PB.03 | int     | TRACESWO |
| PB.04 | int     | TIM3_CH1 (Receiver PWM input) |
| PB.05 | int     | TIM3_CH2 (Receiver PWM input) |
| PB.06 | ext     |   I2C1_SCL (LSM303 Accelerometer/Magnetometer) |
| PB.07 | ext     | I2C1_SDA (LSM303 Accelerometer/Magnetometer) |
| PB.12 | ext     | SPI2_NSS (SPI-2_NNN: communication with FMS) |
| PB.13 | ext     | SPI2_SCK ditto |
| PB.14 | ext     | SPI2_MISO ditto |
| PB.15 | ext     | SPI2_MOSI ditto |

### PORT C
| port  | Int/Ext |  Description |
|-------|---------|--------------| 
| PC.10 | ext | SPI3_SCK  |
| PC.11 | ext | SPI3_MISO |
| PC.12 | ext | SPI3_MOSI |
| PC.14 | int | OSC32_IN |
| PC.15 | int | OSC32_OUT |

### PORT D
| port  | Int/Ext |  Description |
|-------|---------|--------------| 
| PD.03 | ext | TIM2_CH1 (Receiver PWM input) |
| PD.04 | ext | TIM2_CH2 (Receiver PWM input) |
| PD.06 | ext | TIM2_CH4 (Receiver PWM input) |
| PD.07 | ext | TIM2_CH3 (Receiver PWM input) |
| PD.09|  int | Accelerometer value reading duration measurable when `FCB_ACCMAG_DEBUG` is defined in fcb_accelerometer_magnetometer.h` |
| PD.11 | int | Ditto for accelerometer (same define)  |
| PD.12 | ext | TIM4_CH1 (ESC/Motor PWM output) |
| PD.13 | ext | TIM4_CH2 (ESC/Motor PWM output) |
| PD.14 | ext | TIM4_CH3 (ESC/Motor PWM output) |
| PD.15 | ext | TIM4_CH4 (ESC/Motor PWM output) |

### PORT E
| port  | Int/Ext |  Description |
|-------|---------|--------------| 
| PE.00  | int |  L3GD20 INT1 (Interrupt 1) |
| PE.01  | int | L3GD20 DRDY/INT2 (Data ready/interrupt 2) |
| PE.02  | int | LSM303DLHC DRDY (Magnetometer data ready) |
| PE.03  | int | L3GD20 CS_I2C/SPI (Chip select I2C/SPI) |
| PE.04  | int | LSM303DLHC INT1 (Accelerometer DRDY) |
| PE.05  | int | LSM303DLHC INT2 (Interrupt 2) |
| PE.08  | int | LD4 (BLUE LED) |
| PE.09  | int | LD3 (RED LED) |
| PE.10  | int | LD5 (ORANGE LED) |
| PE.11  | int | LD7 (GREEN LED) |
| PE.12  | int | LD9 (BLUE LED) |
| PE.13  | int | LD10 (RED LED) |
| PE.14  | int | LD8 (ORANGE LED) |
| PE.15  | int | LD6 (GREEN LED) |

### PORT F
| port  | Int/Ext |  Description |
|-------|---------|--------------| 
|PF.04  |  ext    | COMP1_OUT    |

### STM32F3Discovery Map
![STM32F3Discovery pinout ](http://www.element14.com/community/servlet/JiveServlet/showImage/102-55746-1-180544/STM32F3DISCOVERY+blk.png)

### Extension Header Map
![IO extension pinout ](https://raw.githubusercontent.com/afconsult-south/dragonfly-fcb/master/doc-latex/images/Pin_out.PNG)