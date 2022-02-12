PicoMite MMBasic is very stable and the official version from [Geoff Graham's](https://geoffg.net/picomite.html) is the one I used here. As there are no specific modifications of the firmware needed for this project, it is not necessary to build it. Nevertheless, for completeness, this is how the firmware can be build under Windows 10's Linux Subsystem (Ubuntu 20.04).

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