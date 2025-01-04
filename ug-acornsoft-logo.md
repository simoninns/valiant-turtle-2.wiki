# Overview
In the source repository is vt2ext.lg - this is an extension file for Acornsoft Logo on the BBC Micro and Master computers.

Note: It is highly recommended to run Acornsoft Logo with a 6502 second processor.  Otherwise it is extremely memory-limited.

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

# Creating the extension
The easiest method to create the extension is to use an emulator such as BeebEm.  To ensure you have enough RAM use a 6502 second processor (which Logo can use)

1. Load logo on BeebEm (issue `*LOGO` once both logo ROMs are available)
1. Open vt2ext.lg in a text editor
1. Type `EDIT`
1. Copy and paste the vt2ext.lg contents into the edit window
1. Press `<COPY>` (this is usually mapped to the END key)
1. Logo will list all the defined procedures as "<name> defined"
1. `SAVE "VT2EXT`

Note: You probably want to have an ADFS/DFS floppy disc image mounted.  The image can be transferred to a real BBC Micro/Master using a Gotek or similar method.