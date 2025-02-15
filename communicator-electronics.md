# Overview
The communicator is only required when using the Valiant Turtle 2 with a retro computer such as the Acorn BBC Micro or Acorn BBC Master.

The only required connection between the retro host and the communicator is RS232/RS432.  When using the communicator with the Valiant Turtle 2 all wireless communication is provided by the on-board Raspberry Pico's BLE Bluetooth module.

The communicator supports additional use-cases and functions allow it to be used as a replacement for the original Valiant Turtle's Infrared Commander.  The communicator provides an optional parallel port interface and an IR communications stage.  These options are *not required* for use with the Valiant Turtle 2.  Please study the schematics for more details.

# Communicator BoM
Note: Verify with KiCAD BoM (which should be considered the master-list)  - The wiki may not show passives, connectors or 3rd party boards.

Note: The IR LEDs, DE15 connector, MS23017_SS, ZXMN3A01F and BSS138s are only required for legacy VT1 support and can be omitted if not required. See schematic for details.

## OSRAM SFH4557 IR LED
- Mouser No: 720-SFH4557
- Mfr. No: SFH 4557 
- https://www.mouser.se/ProductDetail/720-SFH4557

## Green 5mm LED
Any generic high intensity green LED will do (clear lens) 

## Blue 5mm LED
Any generic high intensity blue LED will do (clear lens)

## JST_XH 4 pin connector
JST_XH 2.50mm 4 pin connector

## Qwiic connector (vertical)
J3, Qwiic1, ~, Connector_JST:JST_SH_BM04B-SRSS-TB_1x04-1MP_P1.00mm_Vertical, 1, 
- Mouser No: 485-4328 
- Mfr. No: 4328   
- Adafruit  
- Adafruit Accessories 1mm 4-pin Vertical Connector - JST SH Compatible - 10 pack - Qwiic Compatible 

## DE9 Female (low density)
- Distrelec Article Number: 303-87-604
- Manufacturer Part Number: 618009233821
- Manufacturer:Würth Elektronik
- D-Sub Connector, 10.3mm, Angled, Socket, DE-9, PCB Pins, Black

## DA15 Male (low density)
- Mouser No: 523-L77SDA15S1ACH3F 
- Mfr. No: L77SDA15S1ACH3F    
- Amphenol Commercial Products  
- D-Sub Standard Connectors D-SUB  

## ZXMN3A01F
- Mouser No: 522-ZXMN3A01FTA 
- Mfr. No: ZXMN3A01FTA   
- Diodes Incorporated 
- MOSFETs 30V N-Chnl UMOS  

## BSS138
- Mouser No: 512-BSS138 
- Mfr. No: BSS138  
- onsemi / Fairchild 
- MOSFETs SOT-23 N-CH LOGIC 

## MAX3232
- Mouser No: 595-MAX3232ECDRE4 
- Mfr. No: MAX3232ECDRE4 
- Texas Instruments
- RS-232 Interface IC 3-5.5V MultiCh Line Driver/Receiver 

## MCP23017_SS
- Mouser No: 579-MCP23017T-E/SS 
- Mfr. No: MCP23017T-E/SS 
- Microchip Technology 
- Interface - I/O Expanders 16bit Input/Output Exp I2C interface 