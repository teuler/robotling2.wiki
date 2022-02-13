## MicroPython

[MicroPython](https://micropython.org/) is an implementation of Python for microcontrollers, initiated by Damien George and further developed by a very active group around him. The [documentation](https://docs.micropython.org/en/latest/) is excellent and there are tons of websites, tutorials etc. on the web, which is why I say here no more. 

## Flashing the MicroPython firmware

Official builds for all microcontrollers for which a MicroPython port is available, can be downloaded [here](https://micropython.org/download/). There are also firmware versions for different boards with the [Raspberry Pi Pico (RM2040)](https://micropython.org/download/rp2-pico/) chip. 

> _Important: If a display such as [Pimoroni's Pico Display Pack](https://shop.pimoroni.com/products/pico-display-pack) is to be used, then an extended firmware is required: Pimoroni maintains in their [Pico repository](https://github.com/pimoroni/pimoroni-pico) a fork of MicroPython that supports their gadgets in their repository, from where the [latest firmware](https://github.com/pimoroni/pimoroni-pico/releases/tag/v1.18.1) can be downloaded._

If the Pico already contains UF2 bootloader, which is usually the case, flashing the firmware is easy. To get the board in bootloader mode ready for the firmware update, execute `machine.bootloader()` at the MicroPython REPL. Alternatively, hold down the `BOOTSEL` button while plugging the board into USB. The `.uf2` file downloaded from the aforementioned repository should then be copied to the USB mass storage device that appears. Once programming of the new firmware is complete the device will automatically reset and be ready for use.

Some hints:

- Before loading a new firmeware onto a microcontroller, it can be useful to first "nuke" the controller, meaning to [reset the flash completely](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#resetting-flash-memory). 
  > **Note that this also deletes all files on in the flash! Before updating, always make sure that you have a backup of your code!**
- How to build the MicroPython firmware, is explained [here](https://github.com/teuler/robotling2/wiki/Building-MicroPython).

## Uploading the code

Use your favorite MicroPython IDE to upload the [MicroPython code](https://github.com/teuler/robotling2/tree/main/code/micropython). A relatively simple but very useful IDE is [Thonny](https://thonny.org/), which works out-of-the-box. Alternatively, [Atom](https://atom.io/) offers a plugin called `pymakr` to interact with MicroPython on a microcontroller, but for some reasons it currently (February 2022) does not work well with together with the Pico.