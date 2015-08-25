# Introduction
The Dragonfly system features a Spektrum DX6i control transmitter and Spektrum AR610 receiver which provide a remote interface to pilot the aircraft. The signals are frequency modulated and sent over radio using Spektrum's DSMX technology. The DSMX technology allows the signal to jump between different radio bands depending on the signal quality on each band. The receiver outputs each channel as short pulses (1-2 ms pulse, 22 ms period) where the pulse width indicates the position of the control stick position.

# Transmitter setup
Transmitter profile setup, binding etc.

# Reading from the receiver
STM32 timer peripheral Input Capture feature.

# Manuals
[Spektrum DX6i Manual](https://www.spektrumrc.com/ProdInfo/Files/SPM6600-Manual_DX6i.pdf)
[Spektrum AR610 User Guide](https://www.spektrumrc.com/ProdInfo/Files/SPMAR610_Manual_EN.pdf)