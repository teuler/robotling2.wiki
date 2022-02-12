## MicroPython

[MicroPython](https://micropython.org/) is an implementation of Python for microcontrollers, initiated by Damien George and further developed by a very active group around him. There are tons of websites, tutorials etc. on the web, which is why I keep the introduction short here.

## Loading the MicroPython firmware

Official builds for all microcontrollers for which a MicroPython port is available, can be downloaded [here](https://micropython.org/download/). There are also firmware versions for different boards with the [Raspberry Pi Pico (RM2040)](https://micropython.org/download/rp2-pico/) chip, where also detailed upload instructions are given. 

> _Important: If a display such as [Pimoroni's Pico Display Pack](https://shop.pimoroni.com/products/pico-display-pack) is to be used, then an extended firmware is required: Pimoroni maintains in their [Pico repository](https://github.com/pimoroni/pimoroni-pico) a fork of MicroPython that supports their gadgets in their repository, from where the [latest firmware](https://github.com/pimoroni/pimoroni-pico/releases/tag/v1.18.1) can be downloaded._

Some hints:

- Before loading a new firmeware onto a microcontroller, it can be useful to first "nuke" the controller, meaning to [reset the flash completely](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#resetting-flash-memory). Note that this also deletes all files on in the flash! *Before updating, always make sure that you have a backup of your code!*
- How to build the MicroPython firmware, is explained [here](https://github.com/teuler/robotling2/wiki/Building-MicroPython).
