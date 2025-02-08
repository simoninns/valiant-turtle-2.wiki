# YouTube video
[VT2 Robot construction video](https://www.youtube.com/watch?v=yUQ7HIKU1ps)

# Switch wiring
Cut 2x 24 AWG white wires to 8cm in length.  Solder to the switch (one middle and one outer terminal on the side of the switch with the groove in the shaft):

Cut 2x 24 AWG red and black wires to 10cm in length. Strip one end to 5mm and solder into male 4mm bullet connectors

![Power and Switch cable](./assets/photos/power_switch_cable.jpg)

Note: The cable to board connector is a JST-XH 5 pin 2.54mm connector.

# Power connector
The slightly thicker male connector part goes towards the switch.

![Power and Switch assembly](./assets/photos/power_switch_assem.jpg)

# Servo cable
Cut the servo cable to 11cm and re-crimp the 3 pin dupont connector. Note: Alternately just zip-tie the cable to the right length.

![9G Servo](./assets/photos/servo_9g.jpg)

# Servo horn position
It is recommended to either refrain from mounting the servo or servo horn until after the mainboard electronics are ready and the firmware installed otherwise incorrect horn position can cause the servo to collide with the servo holder and damage the servo.  Once the robot is powered up (and running firmware), attach the servo and it will move (by default to the pen up position).  Then attach the servo horn pointing straight up (i.e. 90 degrees from the wide part of the servo body).  Use the CLI to test pen-up and pen-down positions, then attach the servo to the robot's body.
