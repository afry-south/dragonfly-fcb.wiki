# Introduction
The STM32Cube Embedded Software package includes various tools and libraries useful for development on STM32 32-bit microcontroller devices. The package contents includes:

## Drivers
* CMSIS: Cortex Microcontroller Software Interface Standard
* BSP: Board-specific Package
* HAL Drivers: Hardware Abstraction Layer

## Middlewares
* STemWin: GUI Library
* STM32 TouchSensing Library
* STM32 USB Device Library
* FatFs: Filesystem Library
* FreeRTOS: Real-Time Operating System

# STM32 HAL Driver Library
The Hardware Abstraction Layer (HAL) driver library provides a convenient interface for an application to interact with the microcontroller and all of its peripherals. By abstracting the most low-level access to various registers, development can be sped up and simplified. The HAL Library includes functionality to handle the following MCU and peripheral features:
* ADC: Analog/Digital Converter
* CAN: Controller Area Network
* CEC
* Comp
* CRC: Cyclic Redundancy Check. Currently used to verify data integrity of data backed up to flash memory.
* DAC: Digital/Analog Converter
* DMA: Direct Memory Access
* Flash: Currently used to backup settings structs to flash memory for persistent storage.
* GPIO: General Purpose I/O. Currently used to toggle LEDs and read button input.
* I2C: Inter-Integrated Circuit. Currently used to read LSM303DLHC MEMS accelerometer and magnetometer.
* I2S: Inter-Integrated Circuit Sound
* IRDA
* IWDG: Independent watchdog
* NAND
* NOR
* OPAMP operational amplifier
* PCcard
* PCD: Peripheral Controller Driver. Currently used for low-level USB communication.
* PPP
* PWR: Power management
* RCC: Reset Clock Control. Used to configure and handle clocking of peripherals and I/O.
* RTC: Real-Time Clock
* SDADC: Sigma-Delta ADC
* Smartcard
* SMBus
* SPI: Serial Peripheral Interface. Currently used to read L3DG20 MEMS gyroscope.
* SRAM
* TIM: Timer peripheral. Currently used to provide hardware timer with timebase, control PWM output and read PWM input.
* TSC
* UART: Universal Asynchronous Receiver/Transmitter
* USART: Universal Synchronous/Asynchronous Receiver/Transmitter
* WWDG: Windowed watchdog
* FMC

# More information
* http://www.st.com/web/catalog/tools/FM147/CL1794/SC961/SS1743/LN1897
* http://www.st.com/web/en/news/n3719
* http://www.keil.com/pack/doc/CMSIS/DSP/html/index.html (CMSIS DSP library)
