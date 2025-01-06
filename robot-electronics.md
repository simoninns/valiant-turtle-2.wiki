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
## 8 pin header for DRV8825 breakout boards	
- Mfr. Part No. M20-7820842
- Mouser Part No. 855-M20-7820842
- Harwin
- Headers & Wire Housings 8 PIN SIL VERTICAL SOCKET GOLD+TIN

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

## 74HCT14
TBA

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

# BoM Crosscheck

| Reference | Value | Datasheet | Footprint | Qty | DNP |
|-----------|-------|-----------|-----------|-----|-----|
| A1 | RaspberryPi_Pico_W | https://datasheets.raspberrypi.com/picow/pico-w-datasheet.pdf | Module_RaspberryPi_Pico:RaspberryPi_Pico_Common | 1 | 
| A2,A3 | DRV8825_Breakout |  | Module:Pololu_Breakout-16_15.2x20.3mm | 2 | 
| C1,C2,C4,C7,C11,C14,C15,C16,C17,C18 | 100nF | ~ | Capacitor_SMD:C_0805_2012Metric_Pad1.18x1.45mm_HandSolder | 10 | 
| C3,C5,C6,C8 | 100uF | ~ | Capacitor_SMD:CP_Elec_8x6.2 | 4 | 
| C9 | 1000uF | ~ | Capacitor_SMD:CP_Elec_10x10.5 | 1 | 
| C10 | 1uF | ~ | Capacitor_SMD:C_0805_2012Metric_Pad1.18x1.45mm_HandSolder | 1 | 
| C12,C13 | 10uF Tant | ~ | Capacitor_Tantalum_SMD:CP_EIA-3528-21_Kemet-B_Pad1.50x2.35mm_HandSolder | 2 | 
| D1 | SS34 3A | ~ | Diode_SMD:D_SMC_Handsoldering | 1 | 
| D2 | Power LED | ~ | LED_SMD:LED_0805_2012Metric_Pad1.15x1.40mm_HandSolder | 1 | 
| D3,D4,D5 | WS2812B | https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf | LED_SMD:LED_WS2812B_PLCC4_5.0x5.0mm_P3.2mm | 3 | 
| H1,H2,H3 | Body_MountingHole | ~ | MountingHole:MountingHole_3.2mm_M3 | 3 | 
| H4,H5,H6,H7 | Aux_MountingHole | ~ | MountingHole:MountingHole_3.2mm_M3 | 4 | 
| J1 | Qwiic0 (NF) | ~ | Connector_JST:JST_SH_SM04B-SRSS-TB_1x04-1MP_P1.00mm_Horizontal | 1 | 
| J2 | USART Header | ~ | Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical | 1 | 
| J3 | Qwiic1 | ~ | Connector_JST:JST_SH_SM04B-SRSS-TB_1x04-1MP_P1.00mm_Horizontal | 1 | 
| J4 | Exp. Header | ~ | Connector_PinHeader_2.54mm:PinHeader_1x09_P2.54mm_Vertical | 1 | 
| J5 | Pen Servo Header | ~ | Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical | 1 | 
| J6 | Power Expansion | ~ | Connector_JST:JST_XH_B6B-XH-A_1x06_P2.50mm_Vertical | 1 | 
| J7 | Left Motor | ~ | Connector_JST:JST_XH_B4B-XH-A_1x04_P2.50mm_Vertical | 1 | 
| J8 | Right Motor | ~ | Connector_JST:JST_XH_B4B-XH-A_1x04_P2.50mm_Vertical | 1 | 
| J9 | Battery | ~ | Connector_JST:JST_XH_B5B-XH-A_1x05_P2.50mm_Vertical | 1 | 
| J10 | Eyes | ~ | Connector_JST:JST_XH_B3B-XH-A_1x03_P2.50mm_Vertical | 1 | 
| L1 | 100uH 3A | ~ | Bourns_Inductor:Inductor_SDR1307 | 1 | 
| R1,R2,R3,R4 | 10K | ~ | Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder | 4 | 
| R5 | 1K | ~ | Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder | 1 | 
| R6 | 100R | ~ | Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder | 1 | 
| U1 | 24LC16BT-I/OT | http://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-8859-SEEPROM-AT24CS16-Datasheet.pdf | Package_TO_SOT_SMD:SOT-23-5 | 1 | 
| U2 | LM2576S-5 | http://www.ti.com/lit/ds/symlink/lm2576.pdf | Package_TO_SOT_SMD:TO-263-5_TabPin3 | 1 | 
| U3 | INA260 | http://www.ti.com/lit/ds/symlink/ina260.pdf | Package_SO:TSSOP-16_4.4x5mm_P0.65mm | 1 | 
| U4 | LM1117MP-3.3 | http://www.ti.com/lit/ds/symlink/lm1117.pdf | Package_TO_SOT_SMD:SOT-223-3_TabPin2 | 1 | 
| U5 | 74HCT14 | http://www.ti.com/lit/gpn/sn74HC14 | Package_SO:SO-14_3.9x8.65mm_P1.27mm | 1 | 


