## PicoMite MMBasic

[MMBasic](https://mmbasic.com/) is an implementation of Microsoft BASIC, which runs directly on a selection of microcontrollers, including the [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/) featuring the rp2040 chip. The MMBasic interpreter was created by Geoff Graham; for the full story and detailed information on supported hardware see his [website](https://geoffg.net/). The ["PicoMite"](https://geoffg.net/picomite.html) is a Raspberry Pi Pico running an MMBasic version implemented by Geoff Graham and Peter Mather.

MMBasic allows direcly accessing the microcontroller's hardware, supports many communication protocols, contains drivers for displays and SD cards, and is surprisingly fast. MMBasic features a built-in editor with syntax-highlighting, which means all one needs to program is a terminal program, such as [TeraTerm](https://www.heise.de/download/product/tera-term-51776). The PicoMite firmware is [open source](https://github.com/UKTailwind/PicoMite) and supported by an active [forum](http://www.thebackshed.com/forum/Microcontrollers). In addition, an excellent [manual](https://geoffg.net/Downloads/picomite/PicoMite_User_Manual.pdf) is available.

## Loading the PicoMite MMBasic firmware

How to load the MMBasic firmware onto the Pico is described in the [manual](https://geoffg.net/Downloads/picomite/PicoMite_User_Manual.pdf). Therefore, here only a few hints that I found useful:

- Before loading the PicoMite onto a microcontroller that contains a different firmware (e.g. MicroPython), it can be useful to first "nuke" the controller, meaning to [reset the flash completely](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#resetting-flash-memory).
- When the MMBasic firmware is already installed: Instead of using the BOOTSEL button, simply entering `update firmware` brings up the RPI-RP2 drive and a new version of the MMBasic firmware can be uploaded. 
  > **Note that this also deletes all files on in the flash! Before updating, always make sure that you have a backup of your code!**
- For completeness sake, how to build the PicoMite MMBasic firmware from the Peter Mather's repository, is explained [here](https://github.com/teuler/robotling2/wiki/Building-MicroPython). But there is currently no need for that except maybe curiosity.

## Uploading the code

As described in the [PicoMite Manual](https://geoffg.net/Downloads/picomite/PicoMite_User_Manual.pdf) I recommend [TeraTerm](https://www.heise.de/download/product/tera-term-51776) to interact with MMBasic on the Pico. To transfer one of the the [demo programms](https://github.com/teuler/robotling2/tree/main/code/mmbasic) to the Pico, type `xmodem receive` into the terminal, and then transfer the program from the PC via TeraTerm's menu (File/Transfer/XMODEM/Send). To save programs on the PC, type `xmodem send` and use File/Transfer/XMODEM/Receive.

