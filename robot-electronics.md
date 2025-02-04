# DRV8825 Current Limiting
Note: The current limit should be set BEFORE CONNECTING THE MOTORS.  Too much current to the stepper motor coils can damage the motor.

Connect a multimeter to a convenient ground point (removing the pen servo and using the connector marked "-" works well).  If you have a clipped probe, use it to clip onto the ground point.

The DRV8825 boards must be enabled during this procedure.  Use the MOTOR 1 command or similar to enable the driver boards before continuing.

To increase the current limit value, turn the DRV8825's potentiometer clockwise.  To increase the current limit, turn counter-clockwise.  Use a very small flat bladed screwdriver to turn it.  Be careful as the potentiometer is small - do not use any force when adjusting.

Place the positive multimeter probe onto the top metal part of the DRV8825 board's potentiometer.  The value should be in the region of 0.330 and 0.390 volts (if you are using the recommended stepper motors).  Adjust the potentiometer accordingly until the required range is reached.

If you are not using the recommended stepper motors, please read the DRV8825's datasheet for instructions.

Once the current limit is set, connect the motors and test.

# Eyes
For the eyes the following items are required:

* 2 WS28112B LED boards
* 2.54" pin header (3 pins)
* 3 wires 16cm in length 24 AWG (black, blue and red)
* JST-XH 3 pin female connector with crimp pins

Place the LED boards in the 3D printed template (Note: The template is designed to be temporarily taped down to the table to make construction easier).  Cable entry should be on the right with the arrows on the LEDs pointing left.

![Eyes 1](./assets/photos/eyes1.jpg)

Cut the longer header pins to be the same size on both sides and place in the template grove to straddle the LEDs, then solder in place.

![Eyes 2](./assets/photos/eyes2.jpg)

Solder the 3 wires to the right LED.  Black is ground, blue is data and red is +5Vs.

![Eyes 3](./assets/photos/eyes3.jpg)

Crimp the JST-XH connector at the other end of the cable and wire according to the following photo:

![Eyes Connector](./assets/photos/eyes_connector.jpg)

# Robot Mainboard BoM
Note: Verify with KiCAD BoM (which should be considered the master-list) - The wiki may not show passives, connectors or 3rd party boards.

## 8 pin header for DRV8825 breakout boards	
- Mfr. Part No. M20-7820842
- Mouser Part No. 855-M20-7820842
- Harwin
- Headers & Wire Housings 8 PIN SIL VERTICAL SOCKET GOLD+TIN

## 20 Pin headers for Raspberry Pico (optional, 2 required)
- Mfr. Part No. 61302011821
- Mouser Part No. 710-61302011821
- Wurth Elektronik
- Headers & Wire Housings WR-PHD 2.54mm Socket Header 20 pins

## SS34 Schottky Diode
- Mfr. Part No. B340-13-F
- Mouser Part No. 621-B340-F
- Diodes Incorporated
- Schottky Diodes & Rectifiers 40V 3A

## 100uH Inductor
- Mfr. Part No. SDR1307A-101K 
- Mouser Part No. 652-SDR1307A-101K 
- Bourns
- Power Inductors - SMD Power Inductors - SMD 100uH 10% SMD 1307 AEC-Q200 

## 1000uF Capacitor
- Mfr. Part No. EEE-FN1C102UL
- Mouser Part No. 667-EEE-FN1C102UL
- Panasonic
- Aluminium Electrolytic Capacitors - SMD 16VDC 1000uF 20% 10x10.2mm AEC-Q200

## 100uF Capacitor
- Mfr. Part No. EEE-FK1E101AP
- Mouser Part No. 667-EEE-FK1E101AP
- Panasonic
- Aluminium Electrolytic Capacitors - SMD 100UF 25V FK SMD

## Switching regulator 5V
- Mfr. Part No. LM2576-5.0WU
- Mouser Part No. 998-LM2576-5.0WU
- Microchip Technology 	Switching Voltage Regulators 3A Step-Down SMPS Regulator

## INA260 Power monitor
- Mfr. Part No. INA260AIPW
- Mouser Part No. 595-INA260AIPW
- Texas Instruments 
- Current & Power Monitors & Regulators 36V, 16-bit, precision i2c output current/voltage/power monitor w/ int. shunt resistor 16-TSSOP -40 to 125
 
## LM1117-3.3
- Mfr. Part No. LM1117MPX-3.3/NOPB
- Mouser Part No. 926-LM1117MPX3.3NOPB
- Texas Instruments
- LDO Voltage Regulators 800MA LDO LINEAR REG

## QWIIC Connector
- Mfr. Part No. 4208
- Mouser Part No. 485-4208
- Adafruit
- Adafruit Accessories JST SH 4-pin Right Angle Connector (10-pack) - Qwiic Compatible

## EEPROM
- Manufacturer Part Number: 24LC16BT-I/OT
- Distrelec Article Number: 173-53-967
- Microchip
- 24LC16BT-I/OT - EEPROM I²C / 2-Wire Serial 16KB 400kHz 900ns SOT-23, Microchip

## 74HCT14D
- Mfr. Part No. 74HCT14D(BJ)
- Mouser Part No. 757-74HCT14DBJ
- Toshiba
- Inverters 74HC CMOS logic IC series 5.5V 14 pins

## WS2812 (for PCB)
- Manufacturer Part Number: COM-16346
- Mouser Part No. 474-COM-16346
- SparkFun
- Led Lighting Bars & Strips SMD LED - RGB WS2812B (Strip of 50)
- Note: Widely available on Amazon

## WS2812 (for eyes)
- Manufacturer Part Number: 333054
- Mouser Part No. 392-333054
- Soldered
- LED Lighting Development Tools Smart LED pixel board, WS2812B
- Note: Widely available on Amazon

## JST_XH Connectors
2.50mm JST_XH connectors can be source from low-cost suppliers such as Amazon.

* 1x 6 pin
* 1x 5 pin
* 2x 4 pin
* 1x 3 pin
