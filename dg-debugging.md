# Communicator
The communicator can be configured to send debugging to the debugging header on the PCB (which is connected to the Pico's UART0).  Debugging is 115200 bps 8N1.  A typical minicom command would be:

```
me@mypc01:~$ minicom -b 115200 -o -D /dev/ttyUSB4
```