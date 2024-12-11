# Overview
The host mode is a byte-orientated command mode designed for use with older 8-bit retro hosts.  Instead of a complex interactive CLI it uses a simple bytes-in, bytes-out approach.

The host must first get the communicator into host mode by sending "HOST<CR>" or "host<CR>" (note: if the communicator is already in host mode then it will ignore this request silently).

Then the host sends little-endian 16-bit unsigned values for the command and parameters:
```
<command ID><parameter0><parameter1><parameter2><parameter3>
```
Note that host mode only enforces the minimum number of required parameters.  To decrease host program complexity it is fine to send all three parameters for all commands (even those that require no parameters).

In return the communicator will respond with 3 bytes.  The first byte is an unsigned response code which will be one of the following:
```
0 - OK (command processed)
1 - TIMEOUT (a timeout occurred)
2 - DISCONNECTED (the robot has disconnected)
3 - ERROR (command processing failed)
4 - TOOFEW (too few parameters supplied)
5 - TOOMANY (too many parameters supplied)
6 - INVALID (one or more parameters was invalid/out of range)
7 - UNKNOWN (and unknown error occurred)
```
Note that "TOOMANY" should not occur when using host mode and is included for compatibility with interactive mode.

The remaining 2 bytes are a little-endian signed 16-bit number which is either -1 (command has no response) or a number representing the response of the command (for example, the get-mv command could response 11765 for 11.7V power level).

The response is only send by the communicator once the robot has finished processing the command and, as such, can be used as an indicator that the command is complete and the robot is ready for the next command.
