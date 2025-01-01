# Commands supported by the Valiant Turtle firmware

## connect() -> NoReturn:
Establish a BLE connection to the turtle.

## disconnect() -> NoReturn:
Terminate the BLE connection to the turtle.

## motors(state) -> NoReturn:
Control the state of the motors.
True = Motors on, False = Motors off

## forward(distance: float) -> NoReturn:
Move the turtle forward by a specified distance in mm.

## backward(distance: float) -> NoReturn:
Move the turtle backward by a specified distance in mm.

## left(angle: float) -> NoReturn:
Turn the turtle left by a specified angle in degrees.

## right(angle: float) -> NoReturn:
Turn the turtle right by a specified angle in degrees.

## circle(radius: float, extent: float) -> NoReturn:
Move the turtle in a circle with a specified radius in mm and extent in degrees.

The extent is the number of degrees the 'circle' should continue, for example, to draw a 90 degree arc, set extent=90.

## setheading(angle: float) -> NoReturn:
Set the turtle's heading to a specified angle in degrees.

## setx(x: float) -> NoReturn:
Set the turtle's x-coordinate in mm.

## sety(y: float) -> NoReturn:
Set the turtle's y-coordinate in mm.

## setposition(x: float, y: float) -> NoReturn:
Set the turtle's position to specified x and y coordinates in mm.

## towards(x: float, y: float) -> NoReturn:
Calculate the angle towards a specified x, y position.

## reset_origin() -> NoReturn:
Reset the turtle's origin.  This sets the current position to x = 0, y = 0, heading = 0 (without moving the robot).

## heading() -> float:
Get the turtle's current heading in degrees.

## position() -> tuple[float, float]:
Get the turtle's current position to x, y in mm.

## penup() -> NoReturn:
Lift the pen up.

## pendown() -> NoReturn:
Put the pen down.

## eyes(eye: int, red: int, green :int, blue :int) -> NoReturn:
Set the color of the turtle's eyes. Where eye is one of:

* 0 = Both eyes
* 1 = Left eye
* 2 = Right eye

The red, green and blue parameters are intensity from 0 to 255.

## power() -> tuple[int, int, int]:
Returns the power state of the turtle in the form mV, mA and mW.

## isdown() -> bool:
Check if the pen is down.  Returns True if the pen is down, False if the pen is up.

## set_linear_velocity(target_speed: int, acceleration: int) -> NoReturn:
Set the turtle's linear velocity.  Target speed is in mm/sec and acceleration is mm per second per second.

The linear velocity is used when moving forwards or backwards in a straight line.

## set_rotational_velocity(target_speed: int, acceleration: int) -> NoReturn:
Set the turtle's rotational velocity.

Target speed is in mm/sec and acceleration is mm per second per second.

The rotational velocity is used when moving left, right or in a circle.

## get_linear_velocity() -> tuple[int, int]:
Get the turtle's current linear velocity.

Returns target speed in mm/sec and acceleration in mm per second per second.

## get_rotational_velocity() -> tuple[int, int]:
Get the turtle's current rotational velocity.

Returns target speed in mm/sec and acceleration in mm per second per second.

## set_wheel_diameter_calibration(diameter: int) -> NoReturn:
Set the calibration for the wheel diameter in um (micrometers).  This is the difference between the expected and measured diameter.

## set_axel_distance_calibration(distance: int) -> NoReturn:
Set the calibration for the axel distance in um (micrometers).  This is the difference between the expected and measured diameter.

## get_wheel_diameter_calibration() -> int:
Get the current wheel diameter calibration in um (micrometers).

## get_axel_distance_calibration() -> int:
Get the current axel distance calibration in um (micrometers).

## set_turtle_id(turtle_id: int) -> NoReturn:
Set the turtle's ID.  Valid IDs are 0 to 7.

## get_turtle_id() -> int:
Get the turtle's ID.

## load_config() -> NoReturn:
Load the turtle's configuration from EEPROM.

## save_config() -> NoReturn:
Save the turtle's configuration to EEPROM.

## reset_config() -> NoReturn:
Reset the turtle's configuration to default.

Note: This does not overwrite the EEPROM.  To factory-reset you must issue both reset_config() and save_config()