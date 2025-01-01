# Commands supported by the Valiant Turtle firmware
## motors(state)
Command ID: 1

Control the state of the motors.
True = Motors on, False = Motors off

Note: Setting motors to on will reset the robot's origin to the current position (i.e. X = 0, Y = 0 and heading = 0) as if the reset_origin() command was called.

## forward(distance: float)
Command ID: 2

Move the turtle forward by a specified distance in mm.

## backward(distance: float)
Command ID: 3

Move the turtle backward by a specified distance in mm.

## left(angle: float):
Command ID: 4

Turn the turtle left by a specified angle in degrees.

## right(angle: float):
Command ID: 5

Turn the turtle right by a specified angle in degrees.

## circle(radius: float, extent: float):
Command ID: 6

Move the turtle in a circle with a specified radius in mm and extent in degrees.

The extent is the number of degrees the 'circle' should continue, for example, to draw a 90 degree arc, set extent=90.

## setheading(angle: float):
Command ID: 7

Set the turtle's heading to a specified angle in degrees.

## setx(x: float):
Command ID: 8

Set the turtle's x-coordinate in mm.

## sety(y: float):
Command ID: 9

Set the turtle's y-coordinate in mm.

## setposition(x: float, y: float):
Command ID: 10

Set the turtle's position to specified x and y coordinates in mm.

## towards(x: float, y: float):
Command ID: 11

Calculate the angle towards a specified x, y position.

## reset_origin():
Command ID: 12

Reset the turtle's origin.  This sets the current position to x = 0, y = 0, heading = 0 (without moving the robot).

## heading() -> float:
Command ID: 13

Get the turtle's current heading in degrees.

## position() -> tuple[float, float]:
Command ID: 14

Get the turtle's current position to x, y in mm.

## penup():
Command ID: 15

Lift the pen up.

## pendown():
Command ID: 16

Put the pen down.

## eyes(eye: int, red: int, green :int, blue :int):
Command ID: 17

Set the color of the turtle's eyes. Where eye is one of:

* 0 = Both eyes
* 1 = Left eye
* 2 = Right eye

The red, green and blue parameters are intensity from 0 to 255.

## power() -> tuple[int, int, int]:
Command ID: 18

Returns the power state of the turtle in the form mV, mA and mW.

## isdown() -> bool:
Command ID: 19

Check if the pen is down.  Returns True if the pen is down, False if the pen is up.

## set_linear_velocity(target_speed: int, acceleration: int):
Command ID: 20

Set the turtle's linear velocity.  Target speed is in mm/sec and acceleration is mm per second per second.

The linear velocity is used when moving forwards or backwards in a straight line.

## set_rotational_velocity(target_speed: int, acceleration: int):
Command ID: 21

Set the turtle's rotational velocity.

Target speed is in mm/sec and acceleration is mm per second per second.

The rotational velocity is used when moving left, right or in a circle.

## get_linear_velocity() -> tuple[int, int]:
Command ID: 22

Get the turtle's current linear velocity.

Returns target speed in mm/sec and acceleration in mm per second per second.

## get_rotational_velocity() -> tuple[int, int]:
Command ID: 23

Get the turtle's current rotational velocity.

Returns target speed in mm/sec and acceleration in mm per second per second.

## set_wheel_diameter_calibration(diameter: int):
Command ID: 24

Set the calibration for the wheel diameter in um (micrometers).  This is the difference between the expected and measured diameter.

## set_axel_distance_calibration(distance: int):
Command ID: 25

Set the calibration for the axel distance in um (micrometers).  This is the difference between the expected and measured diameter.

## get_wheel_diameter_calibration() -> int:
Command ID: 26

Get the current wheel diameter calibration in um (micrometers).

## get_axel_distance_calibration() -> int:
Command ID: 27

Get the current axel distance calibration in um (micrometers).

## set_turtle_id(turtle_id: int):
Command ID: 28

Set the turtle's ID.  Valid IDs are 0 to 7.

## get_turtle_id() -> int:
Command ID: 29

Get the turtle's ID.

## load_config():
Command ID: 30

Load the turtle's configuration from EEPROM.

## save_config():
Command ID: 31

Save the turtle's configuration to EEPROM.

## reset_config():
Command ID: 32

Reset the turtle's configuration to default.

Note: This does not overwrite the EEPROM.  To factory-reset you must issue both reset_config() and save_config()