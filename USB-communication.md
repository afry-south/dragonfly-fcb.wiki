# USB COM Port

### Settings up communication with USB over COM Port
Read more about setting up your system for USB COM Port communication under the "Getting started" section of this Wiki.

### Design overview
The FCB communicates over USB as a client using the _Communications Device Class (CDC)_. The USB communication is implemented using the _STM32 USB Device Library_. Interacting with the library, an interface has been created with functions to initialize, receive and transmit data over USB.

Data transmission is handled by two separate threads for data transmitted and received. The data enters FIFO buffers protected by mutexes. Upon data transmission, references to messages entered in the FIFO buffer are stored in a queue on which the transmission thread pends on.

Received messages are parsed and executed by a Command Line Interface making use of the _FreeRTOS+CLI Library_.