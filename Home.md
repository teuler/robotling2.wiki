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

## Publications

Robotling2 was introduced as a community project in the German [Make issue 6'2021](https://www.heise.de/select/make/2021/6/2126409051436893009). The [CO2-sensing version](https://github.com/teuler/robotling2/wiki/CO2-W%C3%A4chter) was featured in [Make issue 2'2023](https://www.heise.de/select/make/2023/2/2304416150000430138).

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Make_06_21.png" width="210" />](https://github.com/teuler/robotling2/blob/main/pictures/Make_06_21.png)
[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Make_02_23.png" width="210" />](https://github.com/teuler/robotling2/blob/main/pictures/Make_02_23.png)

_Cover picture(s): Heise-Verlag. Editor: Carsten Wartmann._

## Content

[Home](https://github.com/teuler/robotling2/wiki)

1. Werkzeuge und Material ([DE](https://github.com/teuler/robotling2/wiki/Werkzeuge-und-Material) | EN)  
2. Aufbau  
2.1 Mechanik ([DE](https://github.com/teuler/robotling2/wiki/Mechanik) | [EN](https://github.com/teuler/robotling2/wiki/Mechanics))  
2.2 Aufbau und Hinweise ([DE](https://github.com/teuler/robotling2/wiki/Aufbau-und-Hinweise-zum-Zusammenbau) | [EN](https://github.com/teuler/robotling2/wiki/Design-and-assembly-notes))   
2.3 Elektronik und Platine ([DE](https://github.com/teuler/robotling2/wiki/Elektronik-und-Platine) | EN)  
3. Sensoren ([DE](https://github.com/teuler/robotling2/wiki/Sensoren) | EN)  
4. Demo ([DE](https://github.com/teuler/robotling2/wiki/Demo) | [EN](https://github.com/teuler/robotling2/wiki/Demo-(EN)))    
5. Erweiterungen & Modifikationen   
5.1 Alternatives Display ([DE](https://github.com/teuler/robotling2/wiki/Alternatives-Display) | [EN](https://github.com/teuler/robotling2/wiki/Extensions-&-Modifications))    
5.2 CO2-Wächter ([DE](https://github.com/teuler/robotling2/wiki/CO2-W%C3%A4chter) | EN)  
6. Galerie ([DE](https://github.com/teuler/robotling2/wiki/Galerie) | EN)  
7. Software - MMBasic  
7.1 MMBasic zum Laufen bringen ([DE](https://github.com/teuler/robotling2/wiki/MMBasic-zum-Laufen-bringen-...) | [EN](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MMBasic))  
7.2 Kommentare zum Programm ([DE](https://github.com/teuler/robotling2/wiki/Kommentare-zum-MMBasic-Programm) | EN)  
7.3 Robotling API ([DE](https://github.com/teuler/robotling2/wiki/Robotling-API-(MMBasic)) | EN)  
7.4 Building PicoMite MMBasic (DE | [EN](https://github.com/teuler/robotling2/wiki/Building-the-PicoMite-MMBasic-firmware))     
8. Software - MicroPython  
8.1 Running MicroPython (DE | [EN](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MicroPython))  
8.2 Building MicroPython (DE | [EN](https://github.com/teuler/robotling2/wiki/Building-MicroPython))  

## Repository structure

```
├───boards                         PCB as .fzz (Fritzing), BOM as .pdf
├───code                           
|    ├───mmbasic                   MMBasic code
|    └───micropython               MicroPython code
├───mods
|    ├───c_otto                    MicroPython code by C. Otto
|    |    └───robotling_lib
|    └───c_wartmann                Blender files by C. Wartmann
|         └───STL
├───pictures                       Pictures for WiKi
└───printed_parts                  Printed parts, .stl, .fcstd
     ├───FreeCAD_files             Original FreeCAD files
     ├───mods_c_otto               Additional FreeCAD, .stl files by C. Otto
     └───deprecated               
```