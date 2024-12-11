# Overview
In the source repository is vt2ext.lg - this is an extension file for Acornsoft Logo on the BBC Micro and Master computers.

For all floor turtles there are a 'standard' set of basic commands: BACK (BK), EXPLORE, FLOOR, FORWARD (FD), HOOT, LEFT (LT), PENDOWN(PD), PENUP(PU), PENUPQ, RIGHT(RT), SCREEN and SENSE.

# Supported primitives
The VT2EXT extension provides the following primitives:

- FORWARD (FD)
- BACK (BK)
- LEFT (LT)
- RIGHT (RT)
- PENDOWN (PD)
- PENUP (PU)
- PENUPQ
- EXPLORE
- FLOOR
- HOOT
- SCREEN
- SENSE
- EYES

# FORWARD and BACK
Syntax: `FORWARD <distance in mm>`

`FORWARD 1` or `BACK 1` moves approximately 1 mm.

# LEFT and RIGHT
Syntax: `LEFT <degrees>`

`LEFT 1` or `RIGHT 1` moves 1 degree around the pen axis of the turtle

# PENUP and PENDOWN
`PENUP` and `PENDOWN` control the turtle's pen holder position

# PENUPQ
`PENUPQ` returns "TRUE if the turtle's pen holder position is up

# EXPLORE
`EXPLORE <distance>` is equivalent to `FORWARD` and is included for compatibility.

# FLOOR
The `FLOOR` command directs turtle commands to the Valiant Turtle 2.  This command turns on the stepper motors and moves the pen holder to the up position.

# HOOT
`HOOT` uses the computer's speaker.

# SCREEN
The `SCREEN` command directs turtle commands to the screen.  This command turns off the stepper motors and moves the pen holder to the up position.

# SENSE
Syntax: `SENSE <item>`

The action of `SENSE` is as follows:

- `SENSE 1` reads the robot's power sensor Voltage
- `SENSE 2` reads the robot's power sensor Current
- `SENSE 3` reads the robot's power sensor Power
- `SENSE 4` returns 1 if the pen is in the up position or 0 if the pen is down

# EYES
Syntax: `EYES <Red> <Green> <Blue>`

The acceptable range of red, green and blue is 0-255.

This command sets the eye colour of the robot to the specified RGB value.
