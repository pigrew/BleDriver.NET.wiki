# Notes on threading of the SerialPort
### General

The SerialPort driver (SerialStream) calls a DataReceived handler (in SerialPort) using a ThreadPool after EVERY block of data is received from the serial port. The handler contains a lock, which causes the BleDriver's DataReceived handler to not be simultaneously called from multiple threads.

This causes a deadlock if the driver sends a second BLE command (and waits for its confirmation message) from within a DataReceived handler.

### Calling commands from within the DataReceived handler
A user may often want to call Ble events in response to a message. But, because of the lock in the SerialPort thread, the received data would never appear. So, either the BleDriver user must queue an function for a different thread so that the DataReceived handler can return, OR the send() function must force a read of the buffer. The second seems like the the driver would be easier to use.

### Event ordering
An additional issue happens if an event message is received in between the command being sent and the command response read.

The user's code may need to know if the event happened BEFORE or AFTER the command was being sent, but this is difficult to implement, so I'll ignore that for now. Discarding the messages seems to be the WRONG thing to do.

Also, the user may try to send a SECOND command during the execution of the first command in response to the event. The second command should WAIT for the first command to finish before it is transmitted.