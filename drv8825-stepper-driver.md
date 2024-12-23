# Datasheets
[DRV8825 Datasheet](https://www.ti.com/lit/ds/symlink/drv8825.pdf?ts=1703760244527&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FDRV8825)

# Stepper connection
There are two pairs of wires which are connected to the two coils of the motor. The wires from one coil get connected to A1 and A2 and the other to B1 and B2, the polarity isn't important.

See section [Stepper Motors](stepper-motors) for details of the required cable.

# Microstep settings
Stepper motors typically have a step size of 1.8° or 200 steps per revolution, this refers to full steps. A microstepping driver such as the DRV8825 allows higher resolutions by allowing intermediate step locations. This is achieved by energizing the coils with intermediate current levels.

For instance, driving a motor in quarter-step mode will give the 200-step-per-revolution motor 800 micro steps per revolution by using four different current levels.
DRV8825-pinout
DRV8825 Pinout

The resolution (step size) selector pins (M0, M1, and M2) allow you to select one of the six step resolutions according to the table below.
| M0	| M1	| M2	| Microstep resolution |
|-------|-------|-------|----------------------|
| Low	| Low	| Low	| Full step |
| High	| Low	| Low	| 1/2 step |
| Low	| High	| Low	| 1/4 step |
| High	| High	| Low	| 1/8 step |
| Low	| Low	| High	| 1/16 step |
| High	| Low	| High	| 1/32 step |
| Low	| High	| High	| 1/32 step |
| High	| High	| High	| 1/32 step |

# How to set the current limit?
Note: This is just generic information - see the robot electronics section for details of how this should be performed on the VT2 robot.

Note: Do this before connecting the motors!

To measure the reference voltage, the driver needs to be powered. The DRV8825 only needs power via VMOT (8.2-45 V) and you need to apply 5 V to RST and SLP otherwise, the driver won’t turn on. It’s best to disconnect the stepper motor while you do this.

| DRV8825 | Connection |
|---------|------------|
| VMOT	  | 8.2-45 V |
| GND	  | Motor ground |
| SLP	  | 5V |
| RST	  | 5V |
| GND	  | Logic ground |

## Current limit formula
The next step is to calculate the current limit with the following formula:

`Current Limit = Vref × 2`

So this means that for a current limit of 1A the Vref should be between 0.4 and 0.5 V (4.5 is a good target).

To select the right current limit, take a look at the datasheet of your stepper motor. If you can’t find the current rating of your motor, I recommend starting with a current limit of 1A. You can always increase it later if your motor/driver is missing steps.

When using the driver in full-step mode, the current through each coil is limited to approximately 70% of the set current limit. This means that you would need to set the current limit 40% higher or 1.4 A in full-step mode. When using microstepping, the formula above applies.

If your motor is making a lot of noise, try to lower the current limit. It’s best to set the current limit just high enough so the motor doesn’t miss steps.

# Heatsink
The DRV8825 driver IC has a maximum current rating of 2.5 A per coil but without a heat sink, it can only supply about 1.5 A per coil before it starts to overheat.

# Pinout
![DRV8825 Breakout board pinout](./assets/DRV8825-pinout.jpg)

# Timing
![DRV8825 Timing](./assets/DRV8825_Timing.png)
