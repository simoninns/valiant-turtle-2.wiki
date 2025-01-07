Note: This section is just for reference - both the communicator and the robot can use the standard Raspberry Pi release of micropython.  This section details how you can move REPL to another serial port on the Pico if desired.

Get the MicroPython source code:
```
cd ~/builds/
git clone https://github.com/MicroPython/MicroPython
cd MicroPython
```
Build the MicroPython cross-compiler:
```
make -C mpy-cross
```
Get the Pico W MicroPython sub-modules:
```
make -C ports/rp2 submodules BOARD=RPI_PICO_W
```
Now make MicroPython for the Pico W:
```
make -C ports/rp2 -j 4 BOARD=RPI_PICO_W
```
You should now have a uf2 firmware image you can install on your Pico W:
```
ls -go ports/rp2/build-RPI_PICO_W/firmware.uf2
```
You should see something like this:
```
-rw-r--r-- 1 1607168 Sep  5 11:42 ports/rp2/build-RPI_PICO_W/firmware.uf2
```
# Configure vREPL on UART0
The MicroPython port for RP-series microcontrollers does not expose REPL over a UART port by default. However this default can be changed in the ports/rp2/mpconfigport.h source file. If you want to use the REPL over UART you’re going to have to build MicroPython yourself, see Section 1.3 for more details.

Go ahead and download the MicroPython source and in ports/rp2/mpconfigport.h change MICROPY_HW_ENABLE_UART_REPL to 1 to enable it.
```
#define MICROPY_HW_ENABLE_UART_REPL (1) // useful if there is no USB
```

# Test
```
cd ports/rp2/build-RPI_PICO_W/
```
```
sdi@sehotitan01:~/github/micropython/ports/rp2/build-RPI_PICO_W$ picotool info -a firmware.uf2
File firmware.uf2:

Program Information
 name:            MicroPython
 version:         v1.25.0-preview.4.g9ea8d2a03.dirty
 features:        thread support
                  UART REPL
 frozen modules:  aioble/security, aioble/l2cap, aioble/client, aioble/central, aioble/server, aioble/peripheral, aioble/device, aioble/core,
                  aioble, urequests, webrepl_setup, webrepl, ssl, ntptime, mip, requests, neopixel, dht, ds18x20, onewire, uasyncio,
                  asyncio/stream, asyncio/lock, asyncio/funcs, asyncio/event, asyncio/core, asyncio, _boot_fat, rp2, _boot
 binary start:    0x10000000
 binary end:      0x100d0208
 embedded drive:  0x1012c000-0x10200000 (848K): MicroPython

Fixed Pin Information
 0:  UART0 TX
 1:  UART0 RX

Build Information
 sdk version:       2.0.0
 pico_board:        pico_w
 build date:        Oct 28 2024
 build attributes:  MinSizeRel
```
# Flash to Pico WH
```
openocd -f interface/cmsis-dap.cfg -f target/rp2040.cfg -c "adapter speed 5000" -c "program firmware.elf verify reset exit"
```