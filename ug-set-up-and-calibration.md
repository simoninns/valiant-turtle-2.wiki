# Performing calibration
Firstly print out a calibration sheet and tape it to a wide-flat surface (a wooden floor or large table).

Power up the Valiant Turtle and run the CLI program:

`python3 vt2_cli.py`

Connect to the turtle and power on the motors:

```
VT2> connect
Connected to BLE peripheral.
VT2> motors on
```

Clear any existing calibration settings:

```
VT2> set_wheel_diameter_calibration 0
VT2> set_axel_distance_calibration 0
```

Now place the robot on the calibration sheet and carefully align the centre-points of the wheels (marked on the side of the robot) with the markings on the calibration sheet:

![Robot on the calibration sheet](./assets/calibration_sheet.jpg)

## Linear calibration
Move the robot forwards 100mm and then backward 100mm:

```
VT2> forward 100
X=100.0 mm, Y=0.0 mm, Heading=0.0 degrees
VT2> backward 100
X=0.0 mm, Y=0.0 mm, Heading=0.0 degree
```

Note: for more accuracy you can repeat the forward/backward motions several times which will show a bigger error that may be easier to read.

Take note of the overshoot/undershoot.  If the robot stops in front of the starting line there is undershoot - if behind the starting line you have overshoot.

Put the amount of error into the Linear calibration section of the Calibration spreadsheet. For example, if the expected distance was 200mm (one time forwards and backwards) and the result was an overshoot of 1 mm, you will need to use 278um calibration:

```
set_wheel_diameter_calibration 278
```

Note: If no error is observed, simply leave the calibration at 0.  Since the wheel and O-ring are usually quite accurate (unlike the axel distance) the observed error is usually very small or zero.

## Rotational calibration
Note: It is important to perform the linear calibration first and set this in the robot (as well as in the spreadsheet) as the rotational calibration is based on this setting.

As before place the robot on the calibration sheet and carefully align the centre-points of the wheels (marked on the side of the robot) with the markings on the calibration sheet.

Now issue the following command to rotate the robot 5 times to the left:

```
left 1800
```

If the robot undershoots, issue `left 1` commands until it is correctly aligned on zero degrees.  For overshoot use `right 1` instead.  Keep track of the number of degrees of error in total.

Now enter the error into the spreadsheet (use negative numbers of degrees for undershoot).  This will give you the calibration um.  The actual result depends on the linear calibration, but for 0 linear calibration and -15 degrees undershoot you will get 1851um for example.  Give this calibration to the robot:

```
set_axel_distance_calibration 1851
```

Now realign the robot with the calibration sheet and issue the `left 1800` command again.  If the turn isn't accurate, clear the axel calibration with `set_axel_distance_calibration 0` and repeat the rotational calibration steps again.

## Saving the calibration settings
In order to store the calibration settings to the turtle's EEPROM issue the following command:

```
save_config
```

If you want to see the turtle's calibration settings you can use the following two commands:

```
VT2> get_axel_distance_calibration
Axel distance calibration: 1729 um
VT2> get_wheel_diameter_calibration
Wheel diameter calibration: 0 um
```



# Technical Overview
There are two different calibrations that affect the accuracy of a differential drive robot; namely the wheel diameter and the axel distance (the distance between the wheels).  The wheel diameter calibration changes both linear and rotational accuracy and the axel distance changes only the rotational accuracy.  Therefore it is necessary to calibrate wheel diameter first.

Note: The required calibration spreadsheet is located in the documentation folder of the git repo as VT2_Calibrations.ods (LibreOffice open document spreadsheet).

Before performing software calibration it is important that the wheels are physically aligned as well as possible.  From the underside of the turtle you will see alignment arrows on both wheel bases.  The point of the arrow should finish dead-centre to the tire and the wheel should not wobble as it is rotated (wobbling is usually caused by overtightening of the wheel hub screws).

In order to software calibrate first line the VT2 robot up on the calibration guide sheet.  There are two small markers showing the mid-point of the wheels on either side of the turtle.  Start by issuing a forwards 1000 command followed by a backwards 1000 command.  The robot should finish back on the calibration sheet exactly in its starting position.  If the robot is not in the correct position use the spreadsheet to calculate the required um adjustment and apply this using the set-cali-wheel command.  Once applied, re-run the test to ensure the calibration is correct.  If you are happy with the calibration, save it using the save-config command.

Once the wheel diameter calibration is complete you can perform the wheel axel distance calibration.  Place the robot on the calibration guide with correct alignment and then issue a left 1800 command.  This will spin the robot 10 times.  When the robot stops, note the number of degrees of error (plus or minus) and use the spreadsheet to calculate the required um adjustment.  Apply the calibration using the set-cali-axel command and then re-run the teat to ensure the calibration is correct.  If you are happy with the calibration, save it using the save-config command.

Note: If either calibration is out by a large margin, go back and double-check the physical calibration of the robot before re-trying the software calibration.
 
# Calibration details
## Linear calibration
Linear calibration is basically correction to the set wheel diameter.  Since the wheel diameter can vary due to printing tolerances and the profile of the O-ring tire, it is necessary to correct any error.

Linear calibration should be performed before rotational calibration.

### Number of rotations
You can calculate the number of wheel rotations required to traverse a number of millimetres using the formula:

`Number of Rotations = Distance to Traverse (mm) / Wheel Circumference (mm)`

The wheel circumference is calculated as:

`Circumference = π * Wheel Diameter`

Note that one 'rotation' is the number of steps required based on the stepper microstep settings.  This is usually 800 steps per rotation.

### Traversed distance
The reverse of this is calculating the circumference based on the actual traversed distance:

`Wheel Diameter = Distance Traversed​ / (Rotations * π)`

### Calculating linear calibration error
You can calculate the difference in wheel diameter based on the expected and observed traversed distances:

```
  Calculate the expected wheel diameter:
    Dexpected = Expected Distance / (Rotations * π)

  Calculate the observed wheel diameter:
    Dobserved = Observed Distance / (Rotations * π)

  Calculate the difference:
    Difference = Dobserved − Dexpected
```

## Calculating rotational calibration error
Before calculating the rotational calibration error you must first establish the observed wheel diameter as this is required for the basis of the rotational calculations.

Rotational calibration is basically a correction to the axel distance (the distance between the centre points of the left and right wheels).  Since the axel distance can vary due to printing tolerances and the position of the wheels on the motor shafts, it is necessary to correct any error.

This error will be seen when the linear calibration is correct but the robot fails to turn the expected number of degrees on it's axis.

### Number of rotations
The axel distance describes the diameter of the turning circle followed by the robot when pivoting around it's fulcrum.  In order to pivot a full 360 degrees the wheels must travel the circumference of the turning circle. So the number of degrees is converted into distance and then (using the linear calculation above) this distance is expressed in rotations.

```
circumference = π * axel distance
distance to traverse (mm) = (circumference / 360) * degrees
Number of Rotations = Distance to Traverse (mm) / Wheel Circumference (mm)
```

This means that, given a measured number of degrees rotated we can calculate the observed axel distance:

`Axle Distance = (Rotations * Wheel Circumference * (360 / Degrees)) / ​​π`

This in turn allows us to calculate the difference between the expected and observed axel distance (providing the required cali-axel parameter).
