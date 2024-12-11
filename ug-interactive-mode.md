The interactive mode is a serial-shell designed for human-machine interaction (for machine to machine see host mode).

# Supported commands
The following commands are supported by the interactive CLI:

- `nop`: No operation
- `motors-on`: Motors on
- `motors-off`: Motors off
- `forward <distance in mm>`: Move forward
- `backward <distance in mm>`: Move backward
- `left <degrees>`: Turn left
- `right <degrees>`: Turn right
- `velocity <Acceleration in mmPSPS"> <Min mmPS> <Max mmPS>`: Set the velocity profile
- `penup`: Lift the pen up
- `pendown`: Lower the pen down
- `left-eye <red> <green> <blue>`: Set the colour of the left eye
- `right-eye <red> <green> <blue>`: Set the colour of the right eye
- `get-mv`: Get the voltage (mV)
- `get-ma`: Get the current (mA)
- `get-mw`: Get the power (mW)
- `get-pen`: Get the pen position (0=down, 1=up)
