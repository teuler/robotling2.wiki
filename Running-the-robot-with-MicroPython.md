## MicroPython

[MicroPython](https://micropython.org/) is an implementation of Python for microcontrollers, initiated by Damien George and further developed by a very active group around him. There are tons of websites, tutorials etc. on the web, which is why I keep the introduction short here

## Loading the MicroPython firmware

Official builds for all microcontrollers for which a MicroPython port is available, can be downloaded [here](https://micropython.org/download/). There are also firmware versions for different boards with the [Raspberry Pi Pico (RM2040)](https://micropython.org/download/rp2-pico/) chip, where also detailed upload instructions are given. Therefore, here only a few hints that I found useful:

- Before loading a new firmeware onto a microcontroller, it can be useful to first "nuke" the controller, meaning to [reset the flash completely](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#resetting-flash-memory). Note that this also deletes all files on in the flash! *Before updating, always make sure that you have a backup of your code!*
- How to build the MicroPython firmware, is explained [here](https://github.com/teuler/robotling2/wiki/Building-MicroPython).
