## Robotling2

Robotling2 is a small, simple 6-legged robot using the new Raspberry Pi microcontroller [RP2040](https://www.raspberrypi.org/documentation/rp2040/getting-started/) as brain. To move around, it uses a simplified tripod walk that requires only three servo motors - inspired by a 20 year old book called ["Insectronics"](https://www.amazon.com/Insectronics-Build-Walking-Robot-Robotics-ebook/dp/B000W10R32).

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Full.png" alt="Drawing" width="420"/>](https://github.com/teuler/robotling2/blob/main/pictures/Full.png)[<img src="https://github.com/teuler/robotling2/blob/main/pictures/GIF3.gif" alt="Drawing" width="420"/>](https://github.com/teuler/robotling2/blob/main/pictures/GIF3.gif)

## Features
* Robotling2 PCB hosts a [RP2040 Pico](https://www.raspberrypi.org/documentation/rp2040/getting-started/)
* Board controls 3 servos and features a "sensor port" with connectors for 3 analog sensors (5V-tolerant), 1 digital I/O, I²C, and UART, as well as 5V and 3.3V power.
* Fits an optional color display ([Pico Display Pack](https://shop.pimoroni.com/products/pico-display-pack))
* All parts 3D printed (except battery case)
* Requires only 3 micro servos (e.g. Tower Pro MG90) 
* Runs on a ~1Ah 1-cell Lipo battery

## History

For project history, see release notes in [ReadMe](https://github.com/teuler/robotling2/blob/main/README.md).

## Content

[Home](https://github.com/teuler/robotling2/wiki)

1. [Mechanik (DE)](https://github.com/teuler/robotling2/wiki/Mechanik)  
2. [Electronics, PCB and parts](https://github.com/teuler/robotling2/wiki/Electronics,-PCB-and-parts)
3. [Hinweise zum Zusammenbau (DE)](https://github.com/teuler/robotling2/wiki/Hinweise-zum-Zusammenbau)  
4. [Sensoren (DE)](https://github.com/teuler/robotling2/wiki/Sensoren) 
5. Software - MMBasic  
5.1 [Running the robot with MMBasic](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MMBasic)  
5.2 [Kommentare zum Programm (DE)](https://github.com/teuler/robotling2/wiki/Kommentare-zum-MMBasic-Programm)  
5.3 [Building PicoMite MMBasic](https://github.com/teuler/robotling2/wiki/Building-the-PicoMite-MMBasic-firmware)  
6. Software - MicroPython  
6.1 [Running the robot with MicroPython](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MicroPython)  
6.2 [Building MicroPython for the Pico](https://github.com/teuler/robotling2/wiki/Building-MicroPython)  
7. [Erweiterungen & Modifikationen (DE)](https://github.com/teuler/robotling2/wiki/Erweiterungen-&-Modifikationen)  

## Publications

Robotling2 was introduced as a community project in the German [Make issue 6'2021](https://www.heise.de/select/make/2021/6/2126409051436893009). 

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Make_06_21.png" width="210" />](https://github.com/teuler/robotling2/blob/main/pictures/Make_06_21.png)

_Cover picture(s): Heise-Verlag. Editor: Carsten Wartmann._

## Repository structure

```
├───boards                         PCB as .fzz (Fritzing), BOM as .pdf
├───code                           
|    ├───mmbasic                   MMBasic code
|    └───micropython               MicroPython code
├───pictures                       Pictures for WiKi
└───printed_parts                  Printed parts, .stl, .fcstd
```