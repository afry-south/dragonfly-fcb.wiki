# Introduction
The Dragonfly system features a _Spektrum DX6i_ control transmitter and _Spektrum AR610_ receiver which provide a remote interface to pilot the aircraft. The signals are frequency modulated and sent over radio using Spektrum's DSMX technology. The DSMX technology allows the signal to jump between different radio bands depending on the signal quality on each band. The receiver outputs each channel as short pulses (1-2 ms pulse, 22 ms period) where the pulse width indicates the position of the control stick position.

# Transmitter Setup

### DX6i transmitter
6 channel transmitter where each stick represents a channel each along with the _Gear/FMode_ and _Flap/Gyro_ switches.

![](http://s11.postimg.org/a0noqmso3/dx6i_map.png)

### Bind transmitter and receiver
A bind procedure must be performed to bind the DX6i transmitter to the AR610 receiver.

0. Make sure the transmitter is turned off.
1. Insert the bind plug in to the receiver BIND/DAT connector. If you can't find the bind plug, shorting minus to signal does the same thing.
2. Set the transmitter in failsafe position (normally throttle stick at the bottom).
3. Hold the _trainer_ switch on the transmitter
4. Power on the transmitter. The receiver should start flashing.
5. Wait until the receiver stops flashing, then release the _trainer_ switch.
6. Release the bind plug. 

### Transmitter Dragonfly profile setup
For the RC transmitter bought for this specific project, a predefined profile should exist on it named "DRAGONFL". The RC transmitter configuration menu is accessed by pressing the bottom right scroller. To select an existing profile, go to "MODEL SELECT" in the menu.

Other RC transmitter settings:
* **Model type:** ACRO (not HELI)
* **Reverse:** THRO-N, AILE-R, EVEL-R, RUDD-R, GEAR-N, FLAP-N
* **Flaps:** Norm 100% UP, LAND 100% DOWN

### Transmitter flight mode settings
* **Idle mode:** Flap/Gyro switch: 0, Gear/FMode switch: 0
* **Raw flight mode:** Flap/Gyro switch: 1, Gear/FMode switch: 1
* **Controlled flight mode:** TBD

Normally, all D/R switches (AIL, ELEV, RUDD) should be set to 0. The MIX/TH HOLD switch should also be set to 0.

# Reading from the receiver
To read from each of the receiver's channels, the STM32 Timer Peripheral Input Capture (IC) feature is used to get a timer count value for each flank of the channel pulse signal. Since a Timer's IC on STM32 only has up to 4 channels, two timers are  needed to collect the 6 receiver channel pulses. The pulses sent from the receiver are typically ~1-2 ms width with a period of ~22 ms.

It is the pulse width that encodes the received transmitter stick action and is therefore the most relevant quantity when reading the signals from the receiver. As example, the aileron channel outputs ~1 ms when the transmitter control stick is held in one direction and ~2 ms when it is held in the opposite direction.

# Calibrating the RC transmission
To perform a calibration of the receiver channels, the CLI command "start-receiver-calibration" must be sent over USB COM port. The receiver channels will then be sampled for up to RECEIVER_MAX_CALIBRATION_DURATION during which the user must first set all sticks in their center positions and shortly after push all the sticks in to their top and bottom ranges cyclically as well as toggling the aux1 and gear switches a few times.

Naturally, the receiver must be actively reading from the transmitter so checking that these are binded and by calling IsReceiverActive() before starting the calibration, this is assured.

During calibration, the command "stop-receiver-calibration" must be sent to finalize the calibration procedure. If it is not sent within RECEIVER_MAX_CALIBRATION_DURATION time, the calibration will time out.

# Manuals
* [Spektrum DX6i Manual](https://www.spektrumrc.com/ProdInfo/Files/SPM6600-Manual_DX6i.pdf)
* [Spektrum AR610 User Guide](https://www.spektrumrc.com/ProdInfo/Files/SPMAR610_Manual_EN.pdf)