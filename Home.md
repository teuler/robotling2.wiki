## Robotling2

Robotling2 is a small, simple 6-legged robot using the new Raspberry Pi microcontroller [RP2040](https://www.raspberrypi.org/documentation/rp2040/getting-started/) as brain. To move around, it uses a simplified tripod walk that requires only three servo motors - inspired by a 20 year old book called ["Insectronics"](https://www.amazon.com/Insectronics-Build-Walking-Robot-Robotics-ebook/dp/B000W10R32).

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/GIF3.gif" alt="Drawing" width="420"/>](https://github.com/teuler/robotling2/blob/main/pictures/GIF3.gif)[<img src="https://github.com/teuler/robotling2/blob/main/pictures/IMG_7990.png" alt="Drawing" width="420"/>](https://github.com/teuler/robotling2/blob/main/pictures/IMG_7990.png)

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

1. [Mechanik](https://github.com/teuler/robotling2/wiki/Mechanik)  
2. [Aubau und Hinweise zum Zusammenbau](https://github.com/teuler/robotling2/wiki/Aufbau-und-Hinweise-zum-Zusammenbau)  
3. [Elektronik, Platine und Teile](https://github.com/teuler/robotling2/wiki/Elektronik,-Platine,-und-Teile)  
4. [Sensoren](https://github.com/teuler/robotling2/wiki/Sensoren) 
5. [Demo](https://github.com/teuler/robotling2/wiki/Demo)  
6. [Erweiterungen & Modifikationen](https://github.com/teuler/robotling2/wiki/Erweiterungen-&-Modifikationen)  
7. [Galerie](https://github.com/teuler/robotling2/wiki/Galerie)  
8. Software - MMBasic  
8.1 [Running MMBasic (EN)](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MMBasic)  
8.2 [Kommentare zum Programm](https://github.com/teuler/robotling2/wiki/Kommentare-zum-MMBasic-Programm)  
8.3 [Building PicoMite MMBasic (EN)](https://github.com/teuler/robotling2/wiki/Building-the-PicoMite-MMBasic-firmware)  
9. Software - MicroPython  
9.1 [Running MicroPython (EN)](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MicroPython)  
9.2 [Building MicroPython (EN)](https://github.com/teuler/robotling2/wiki/Building-MicroPython)  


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
     ├───FreeCAD_files 
     └───preliminary               
```