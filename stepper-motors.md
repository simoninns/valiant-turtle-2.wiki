# TwoTrees 17HS4023 NEMA 17 pancake
Twotrees Stepper Motor Nema 17 1.0A Stepper Motors, 17HS4023

![17HS4023 Specification](./assets/17HS4023_spec.jpg)

![17HS4023 Mechanical](./assets/17HS4023_mech.jpg)

##  Product description
Package including:5pcs 17HS4023

This bipolar nema 17-stepper motor has a stepper angle of 1.8 degrees and a size of 42 x 42 x 23 mm

It has 4 wires with 1 meter cable and 2.54mm pitch connector, each phase attracts power 1.0A with fastener 42Ncm (60oz)

Ideal for 3D printers as well as CNC and robot applications.

Stepper Motor Specification:
- Engine Type:Bipolar Stepper
- Step Angle:1.8 Degree
- Holding Torque: 60 oz
- Rated current/phase:1.0A
- Frame size: 42 x 42 mm
- Body Length:23mm
- Shaft length: 22 mm
- Weight: 137g

# Cabling
## Pin out of the stepper motor
| Wire | Coil | Description |
| ---- | ---- | ----------- |
|  1   | A    | Coil 1A     |
|  2   |      |             |
|  3   | B    | Coil 2A     |
|  4   | C    | Coil 1B     |
|  5   |      |             |
|  6   | D    | Coil 2B     |

# Pin out of robot
| Wire | Coil | DRV8825 |
| ---- | ---- | ------- |
|  1   | D    | A2      |
|  2   | C    | B1      |
|  3   | B    | A1      |
|  4   | A    | B2      |

# Cable wiring
```
Stepper -> Robot
1 -> 4
3 -> 3
4 -> 2
5 -> 1
```
Cable length is approximately 100mm

![Stepper cable](./assets/photos/stepper_cable.jpg)

Note: The stepper connector is not the same type as the JST-XH used on the robot mainboard. If modifying existing cables it's recommended to keep the 6-pin servo end of the cable, cut to 110mm and then fit a new JST-XH 4 pin according to the pin-outs above.