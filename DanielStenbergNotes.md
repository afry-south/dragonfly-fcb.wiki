This is where Daniel keeps his FCB notes.

### Notes to self
* Use printing to terminal in code (receiver.c, print some information, calibration values, receiver pulse values, period etc)
* Replace floats with int values (for instance, use milli Newton instead of Newton etc.)
* Calculate Moment of inertia (approx.) and Mass of quadrotor UAV. Could these be identified online?
* Gather all relevant documentation in a suitable place (add the STM32F3 HAL and STM32CubeF3 .pdf's) to ONE project site. Store this documentation elsewhere?
* Uses of DMA to set/read PWM?
* Use STM32/ARM-Cortex simulator? QEMU: http://wiki.qemu.org/Main_Page, http://gnuarmeclipse.livius.net/wiki/How_to_use_QEMU. Support STM32F3Discovery "STM32F3-Discovery    ST Discovery kit for STM32F303 line (Experimental)"
* Investigate motor and ESC:s. Check how input signals relate to 3-phase sinusoid output. Make a DC motor model (first order, use motor KV value, Jr inertia of motor+propeller etc) and calculate time constant. Set up an optical rpm sensor (led lamp+photoresistor) and check the rpm on oscilloscope (2 pulses per revolution if measured through propeller disc).
* Risk analysis, functional safety analysis - classification (SIL?)
* Failt detection and handling
* Make a motor configuration struct typedef so that each motor channel (1-4) can be enumerated with a different motor number. Define forward as between motor 1 and 2?
* Scilab + XCos simulator (also used for HIL?)
* Use low power mode / sleep mode in main loop to save MCU power? (Peripheral must be kept running and system must be able to wake up from any interrupt source)

### Future ideas and plans
* Online identification of thrust and drag coefficients (using sensor readings/estimation)
* Extended Kalman filter or other non-linear estimation could improve upon the Linear Kalman filter
* DF Simulator SW on PC. HIL (Hardware in loop) with the FCB.
* Flight logging (probably needs an external memory) -> Visualize performed flight in PC app. Done by Linux board?
* Flash writing stalls CPU if executed from flash.
* Perhaps an STM32 Nucleo board would have been an easier HW platform to work with?
* Way ahead, it might be fun to replace the Discovery board with a self-designed PCB where sensors, I/O connectors etc could be chosen with care.
* Build our own ESC:s to drive the motors (analog circuits? FPGA?)
* Use STMStudio tool for non-intrusive debugging and static code analysis
* USB: If CDC is deemed to slow, perhaps use other class such as HID
* mp3-player and speaker to give audio feedback to user?
* Voice recognition. Command the UAV with voice commands.