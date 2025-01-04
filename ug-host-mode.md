# Overview
The communicators serial comms mode is a byte-orientated command mode designed for use with older 8-bit retro hosts.  Instead of a complex interactive CLI it uses a simple bytes-in, bytes-out approach.

Then the host sends 5 little-endian 16-bit signed values; one for the command ID and four for the parameters:
```
<command ID><parameter0><parameter1><parameter2><parameter3>
```
Note that 4 parameters must be sent regardless of the command.  Unused parameters should have a value of zero.

Valid command IDs are as follows (Note: Command IDs start from 32 to avoid clashing with ASCII control characters):
```
Command ID 32: 65 Motors [0=Off, 1=On]
Command ID 33: 66 Forward [mm]
Command ID 34: 67 Backward [mm]
Command ID 35: 68 Left [degrees]
Command ID 36: 69 Right [degrees]
Command ID 37: 70 Pen up
Command ID 38: 71 Pen down
Command ID 39: 72 Eyes [red] [green] [blue]
Command ID 40: 73 is pen down? (Pen)
Command ID 41: 74 Get power mV
Command ID 42: 75 Get power mA
Command ID 43: 76 Get power mW
```
The command IDs are local to the serial host interface (and are mapped to the robot's firmware commands which may have completely different IDs).

In return the communicator will respond with 3 bytes.  The first byte is an unsigned result code which will be one of the following:
```
-1: Error
 0: OK
```

The remaining 2 bytes are a little-endian signed 16-bit number which is either -1 (command has no response) or a number representing the response of the command (for example, the 'Get power mV' command could response 11765 for 11.7V power level).

The response is only send by the communicator once the robot has finished processing the command and, as such, can be used as an indicator that the command is complete and the robot is ready for the next command.
