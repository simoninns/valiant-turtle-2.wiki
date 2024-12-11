# RS232 Standard
## DTE - Data Terminal Equipment
This is a host/computer and should provide a DB9 Male connector

![DB9 RS232 Male Pinout](./assets/DB9-Male-Pinout.png)

## DCE - Data Communications Equipment
This is a device that the host/computer uses for communication and should provide a DB9 Female connector

![DB9 RS232 Male Pinout](./assets/DB9-Female-Pinout.png)

# Ubuntu serial ports
To view the available serial port devices under Ubuntu, use the following command:

```
ls -l /dev/ttyUSB* /dev/ttyACM*
```