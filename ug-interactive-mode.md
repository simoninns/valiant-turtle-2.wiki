Note: This is superseded by the python3 vt2_cli.py application.

The interactive mode is a serial-shell designed for human-machine interaction (for machine to machine see host mode).

# Supported commands
The following commands are supported by the interactive CLI:

## Local commands
* help - show this help text
* host - switch to host shell mode

## Robot commands
* nop - No operation
* motors [State] - Motors (0=off, 1=powered)
* forward [Distance (mm)] - Move forward
* backward [Distance (mm)] - Move backward
* left [Degrees] - Turn left
* right [Degrees] - Turn right
* pen [Position] - Lift the pen up (0 = down, 1 = up)
* eyes [Eye ID] [Red] [Green] [Blue] - Set eye colour (0=both, 1=left, 2=right)
* get-mv - Get the voltage (mV)
* get-ma - Get the current (mA)
* get-mw - Get the power (mW)
* get-pen - Get the pen position (0=down, 1=up)
* set-linear-v [Max mm/s] [Acceleration in mm/s^2] - Set the linear velocity
* set-rotation-v [Max mm/s] [Acceleration in mm/s^2] - Set the rotational velocity
* get-linear-m - Get the linear max speed (in mm/s)
* get-linear-a - Get the linear acceleration (in mm/s^2)
* get-rotation-m - Get the rotational max speed (in mm/s)
* get-rotation-a - Get the rotational acceleration (in mm/s^2)
* set-cali-wheel [um] - Wheel diameter calibration (in micrometers)
* set-cali-axel [um] - Axel distance calibration (in micrometers)
* get-cali-wheel - Get the wheel diameter calibration (in micrometers)
* get-cali-axel - Get the axel distance calibration (in micrometers)
* set-turtle-id [ID] - Set the turtle ID (0-7)
* get-turtle-id - Get the turtle ID
* load-config - Reload configuration from EEPROM
* save-config - Save configuration to EEPROM
* reset-config - Reset configuration to defaults
