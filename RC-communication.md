# Introduction
The Dragonfly system features a _Spektrum DX6i_ control transmitter and _Spektrum AR610_ receiver which provide a remote interface to pilot the aircraft. The signals are frequency modulated and sent over radio using Spektrum's DSMX technology. The DSMX technology allows the signal to jump between different radio bands depending on the signal quality on each band. The receiver outputs each channel as short pulses (1-2 ms pulse, 22 ms period) where the pulse width indicates the position of the control stick position.

# Transmitter Setup

### DX6i transmitter
6 channel transmitter where each stick represents a channel each along with the _gear_ and _flap_ switches.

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
_TODO: Specify how to setup a profile for Dragonfly on the DX6i._

# Reading from the receiver
STM32 timer peripheral Input Capture feature.

# Manuals
[Spektrum DX6i Manual](https://www.spektrumrc.com/ProdInfo/Files/SPM6600-Manual_DX6i.pdf)
[Spektrum AR610 User Guide](https://www.spektrumrc.com/ProdInfo/Files/SPMAR610_Manual_EN.pdf)