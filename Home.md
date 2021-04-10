## Robotling2

Robotling2 is a small, simple 6-legged robot using the new Raspberry Pi microcontroller [RP2040](https://www.raspberrypi.org/documentation/rp2040/getting-started/) as brain. To move around, it uses a simplified tripod walk that requires only three servo motors - inspired by a 20 year old book called ["Insectronics"](https://www.amazon.com/Insectronics-Build-Walking-Robot-Robotics-ebook/dp/B000W10R32).

### Video(s)
[Video 1](https://www.youtube.com/watch?v=-2sHaOSrgGA)

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/GIF_assembly.gif" alt="Drawing" width="720"/>](https://github.com/teuler/robotling2/blob/main/pictures/GIF_assembly.gif)

### Features
* Robotling2 PCB hosts a [RP2040 Pico](https://www.raspberrypi.org/documentation/rp2040/getting-started/)
* Board controls 3 servos and features a "sensor port" with connectors for 3 analog sensors (5V-tolerant), 1 digital I/O, I²C, and UART, as well as 5V and 3.3V power.
* Fits an optional color display ([Pico Display Pack](https://shop.pimoroni.com/products/pico-display-pack))
* All parts 3D printed (except battery case)
* Requires only 3 micro servos (e.g. Tower Pro MG90) and runs on 2 AAA batteries

### Content

1. Mechanics
2. [Electronics](https://github.com/teuler/robotling2/wiki/Electronics)
3. PCBs
4. [Building MicroPython](https://github.com/teuler/robotling2/wiki/Building-MicroPython)

## Repository structure

```
├───boards                         PCB as .fzz (Fritzing), BOM as .pdf
├───code                           (Micro)Python code
|    └───robotling2                Firmware
├───pictures                       Pictures for WiKi
└───printed_parts                  Printed parts, .stl, .fcstd
```