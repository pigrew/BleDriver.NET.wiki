# Notes on threading of the SerialPort

### General

The SerialPort driver (SerialStream) calls a DataReceived handler (in SerialPort) using a ThreadPool after EVERY block of data is received from the serial port. The handler contains a lock, which causes the BleDriver's DataReceived handler to not be simultaneously called from multiple threads.

This causes a deadlock if the driver sends a second BLE command (and waits for its confirmation message) from within a DataReceived handler.

### Event ordering
An additional issue happens if an event message is received in between the command being sent and the command response read.

The user's code may need to know if the event happened BEFORE or AFTER the command was being sent, but this is difficult to implement, so I'll ignore it for now. Discarding the messages seems to be the WRONG thing to do.


