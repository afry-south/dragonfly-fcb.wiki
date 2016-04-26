# Serial Communication

## Settings up communication with USB over COM Port
Read more about setting up your system for USB COM Port communication under the "Getting started" section of this Wiki.

## Setting up communication over UART/RS232
The UART communication can be debugged with a PC using a UART-RS232/USB converter such as the FTDI TTL-232r cable. The UART if configured as follows:

* Baudrate: 115200
* Data format: 8N1

## Design overview
The FCB communicates over USB as a client using the _Communications Device Class (CDC)_. The USB communication is implemented using the _STM32 USB Device Library_. Interacting with the library, an interface has been created with functions to initialize, receive and transmit data over USB.

Data transmission is handled by two separate tasks for data transmitted and received. The data enters FIFO buffers protected by mutexes. Upon data transmission, references to messages entered in the FIFO buffer are stored in a queue on which the transmission thread pends on.

* **USB and UART Rx tasks:** Pends on receive semaphore, enters data into FIFO buffer, enters reference to data in FIFO buffer into queue.
* **USB and UART Tx tasks:** Pends on queue, pends on buffer that queue items refere to, reads data from queue item buffer then sends data over USB/UART.

## Command Line Interface
Received messages are parsed and executed by a _Command Line Interface (CLI)_ making use of the _FreeRTOS+CLI Library_. A command consists of the command string and a number of parameters and ends with the newline character `\r` (`\r\n` also works). A list of all available commands is presented if the `help` command is entered.

## Source
* **usbd_cdc_if.c** - Provides the lower levels of USB CDC functionality with a communication interface. Contains two separate tasks. One task reads input data through a buffer, sends it to the CLI and outputs command responses to an output buffer and message queue. The other task empties the message queues and reads data from the output buffer.
* **uart.c** - Similar to its USB counterpart, this module configures and handles the UART and calls the CLI parser.
* **com_cli.c** - Implements various commands and outputs command data back to CLI caller.

# Data serialization
For some CLI commands, the data response can optionally be encoded with _Google Protocol Buffer_ (protobuffer) serialization (most often entering the parameter `p`). Each serialized response is started by a header which states the data message type ID (encoded as a single byte value), the size of encoded data (encoded as 2 bytes value, not including the end of message characters `\r\n`) and a 32-bit CRC (CRC-32-IEEE standard) of the encoded data (4 bytes).

`[ID 1 byte][Length 2 bytes][CRC 4 bytes][Encoded data n bytes]\r\n`

For instance `get-receiver p\r` will get the receiver values encoded with protocol buffer (`get-receiver n\r` will print it as human-readable text). The response in a terminal window will be on the form `[01][00]B3C23~j3([encoded receiver values]\r\n`, where `[01]` is the receiver values enum, `[00]B` is equivalent to 66 (ASCII) indicating size of data in this case and `B3C23~j3` is the CRC taken over the encoded data.

The Protocol Buffer implementation used for FCB is nanopb, which is a light-weight implementation design for use in memory-constrained systems. 

* Nanopb: http://koti.kapsi.fi/jpa/nanopb/
* Google Protocol Buffers: https://developers.google.com/protocol-buffers

## Data serialization message types
The following protobuffer serialization message types are specified by the following enums
`RC_VALUES_MSG_ENUM = 1,`<br>
`MOTOR_VALUES_MSG_ENUM = 2,`<br>
`SENSOR_SAMPLES_MSG_ENUM = 3,`<br>
`FLIGHT_STATE_MSG_ENUM = 4,`<br>
`PID_CTRLPARAMS_MSG_ENUM = 5,`<br>
`CTRL_REFSIGNALS_MSG_ENUM = 6,`<br>
`SIMULATED_STATES_ENUM = 7`