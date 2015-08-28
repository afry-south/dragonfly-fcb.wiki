## USB COM Port
Read more about setting up your system for USB COM Port communication under the "Getting started" section of this Wiki.

The FCB communicates over USB as a client using the Communications Device Class (CDC).

Data transmission is handled by two separate threads for data transmitted and received. The data enters FIFO buffers protected by mutexes. Upon data transmission, references to messages entered in the FIFO buffer are stored in a queue on which the transmission thread pends on.

## Wifi

A wifi card is mounted on the aircraft, but is currently not used.