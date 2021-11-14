## PicoMite MMBasic

[MMBasic](https://mmbasic.com/) is an implementation of Microsoft BASIC, which runs directly on a selection of microcontrollers, including the [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/) featuring the rp2040 chip. The MMBasic interpreter was created by Geoff Graham; for the full story and detailed information on supported hardware see his [website](https://geoffg.net/). The ["PicoMite"](https://geoffg.net/picomite.html) is a Raspberry Pi Pico running an MMBasic version implemented by Geoff Graham and Peter Mather.

MMBasic allows direcly accessing the microcontroller's hardware, supports many communication protocols, contains drivers for displays and SD cards, and is surprisingly fast. MMBasic features a built-in editor with syntax-highlighting, which means all one needs to program is a terminal program, such as [TeraTerm](https://www.heise.de/download/product/tera-term-51776). The PicoMite firmware is [open source](https://github.com/UKTailwind/PicoMite) and supported by an active [forum](http://www.thebackshed.com/forum/Microcontrollers). In addition, an excellent [manual](https://geoffg.net/Downloads/picomite/PicoMite_User_Manual.pdf) is available.

## Loading the PicoMite MMBasic firmware

How to load the MMBasic firmware onto the Pico is described in the [manual](https://geoffg.net/Downloads/picomite/PicoMite_User_Manual.pdf). Therefore, here only a few hints that I found useful:

- Before loading the PicoMite onto a microcontroller that contains a different firmware (e.g. MicroPython), it can be useful to first "nuke" the controller, meaning to [reset the flash completely](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#resetting-flash-memory).
- When the MMBasic firmware is already installed: Instead of using the BOOTSEL button, simply entering `update firmware` brings up the RPI-RP2 drive and a new version of the MMBasic firmware can be uploaded.

## Building the PicoMite MMBasic firmware

Just for completeness, this is how the firmware can be build under Windows 10's Linux Subsystem (Ubuntu 20.04).

1. Cloning `PicoMite` and the Pico-SDK:
   ```
   git clone https://github.com/teuler/PicoMite.git
   cd PicoMite
   git clone https://github.com/raspberrypi/pico-sdk.git
   cd pico-sdk
   git submodule update --init
   export PICO_SDK_PATH=~/PicoMite/pico-sdk/
   ```
2. According to the [Pico-SDK ReadMe](https://github.com/raspberrypi/pico-sdk#readme), this installs the tool chain:
   ```
   sudo apt install cmake gcc-arm-none-eabi libnewlib-arm-none-eabi libstdc++-arm-none-eabi-newlib
   ```
   However, this installs a compiler version that is too old and produces a `region RAM overflowed` error when trying to build PicoMite.
   My awkward solution is as follows:
   ```
   sudo apt remove gcc-arm-none-eabi
   cd /opt
   sudo wget "https://developer.arm.com/-/media/Files/downloads/gnu-rm/10-2020q4/gcc-arm-none-eabi-10-2020-q4-major-x86_64-linux.tar.bz2"
   sudo tar -jxf gcc-arm-none-eabi-10-2020-q4-major-x86_64-linux.tar.bz2
   sudo rm gcc-arm-none-eabi-10-2020-q4-major-x86_64-linux.tar.bz2
   export PATH="/opt/gcc-arm-none-eabi-10-2020-q4-major/bin:$PATH"
   ```
3. Now the firmware can be build:
   ```
   cd ~/PicoMite/PicoMite
   mkdir build
   cd build
   cmake ..
   make PicoMite
   ```


