- [Overview](#Electronics_Overview)
- [Connectors](#Electronics_Connectors)
- [PCB](#Electronics_PCB)
- [Parts](#Electronics_Parts)

## Overview <a name="Electronics_Overview"></a>

> Note: _The pictures show PCB version v0.2, which differs slightly from the current version v0.4 (see [below](https://github.com/teuler/robotling2/wiki/Electronics-and-PCB#pcb))._

Top side of board (w/o Display Pack; see inset):

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Robotling2_board_v1_a_tn.jpg" alt="Drawing" width="720"/>](https://github.com/teuler/robotling2/blob/main/pictures/Robotling2_board_v1_a_tn.jpg)

Bottom side of board w/ RP2040 Pico:

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Robotling2_board_v1_b_tn.jpg" alt="Drawing" width="720"/>](https://github.com/teuler/robotling2/blob/main/pictures/Robotling2_board_v1_b_tn.jpg)

## Connectors <a name="Electronics_Connectors"></a>

Connector | Description | MicroPython
--- | --- | ---
**J1** | Battery connector (e.g. a 2x AAA battery pack) |
**J2** | Socket for a [5V step-up voltage converter](https://www.pololu.com/product/2564) module, which supplies all 5V functions on the board. |
**J3** | Selects the voltage source for the Pico. With sensor port to the left, setting the jumper [oo]o connects the Pico to the 5V step-up voltage converter, o[oo] connects it directly to the battery |
**J4** | Auxiliary connector w/ `D9`, 5V and ground | 
**M1,2,3** | Connectors for servos 1, 2 and 3, with `D` marking the digital signal (usually yellow) |
**Sensor port** | From top left to bottom right: |
<br> | UART channel 1 <br>I²C <br>Analog-in channel 0 <br>Analog-in channel 1 <br>Digital I/O pins <br>Analog-in channel 2 | `D4`(rx),`D5`(tx) <br>`D0`(sda),`D1`(scl) <br>`D26`(ADC0) <br>`D27`(ADC1) <br>`D3`,`D22` <br>`D28`(ADC2) |
<br> | Note that except for the I²C connector, which has a 3V line, all connectors feature 5V support and ground. | 

## PCB <a name="Electronics_PCB"></a>

The current version is v0.4, which is shown here:

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/robotling2_v4_Leiterplatte.png" alt="Drawing" width="720"/>](https://github.com/teuler/robotling2/blob/main/pictures/robotling2_v4_Leiterplatte.png)

* __v0.4 - Minor revisions__
  - Pin 22 now available at the sensor port
  - Pin 9 available via a new 3-pin socket (w/ ground and 5V), e.g. for a NeoPixel (not yet tested)
* __v0.3 - Minor revisions__
  - Servo motor M3 nows uses pin 21 instead of pin 9, because pin 9 is affected by the pico display board (ie. the PWM control of the RGB LED; for details, see [here](https://github.com/pimoroni/pimoroni-pico/issues/119))
  - A new jumper (J3) allows to select from which voltage source the Pico is supplied - directly the battery or the 5V step-up converter. Supplying the Pico directly from 2 AAA batteries seem to have the disadvantage that even when the batteries are still quite o.k., voltage drops (e.g. by activating the motors) cause the Pico to reboot.
* __v0.2 - Initial release__

## Parts <a name="Electronics_Parts"></a>

Label(s) | | Part | Supplier
--- | --- | --- | ---
J1 | 1x | 2x1 pin male header |
J3, J4, M1-3 | 5x | 3x1 pin male headers |
Sensor port | 1x | 10x2 pin angled male header | Reichelt <br>[MPE 088-2-020](https://www.reichelt.de/stiftleisten-2-54-mm-2x10-gewinkelt-mpe-088-2-020-p119907.html?&trstct=vrt_pdn&nbc=1)
J2 | 1x | Pololu 5V Step-Up Voltage Regulator U1V10F5 | Eckstein <br>[PO2564](https://eckstein-shop.de/Pololu5VStep-UpSpannungsreglerU1V10F5)
S1 | 1x | Switch | Eckstein <br>[AF805](https://eckstein-shop.de/AdafruitBreadboard-friendlySPDTSlideSwitchSchiebeschalter)
S2 | 1x | Button | 
Q1 | 1x | MOSFET DMG2305UX | Mouser <br>[DMG2305UX](https://www.mouser.de/c/?q=DMG2305UX)
LED1 | 1x | 3-mm LED |
R1, R3, R4 | 3x | 1kΩ
R2, R5, R6 | 3x | 1.5kΩ 
R7, R8 | 2x | 8.2kΩ
R9 | 1x | 220Ω
Microcontroller | 1x | Raspberry Pi Pico | e.g. Reichelt <br>[RASP PI PICO](https://www.reichelt.de/raspberry-pi-pico-rp2040-cortex-m0-microusb-rasp-pi-pico-p295706.html?&trstct=pol_1&nbc=1)
Display | 1x | 1.14" RGB LCD Pico Display Pack (Pimoroni) | e.g. Elektorstore <br>[19762](https://www.elektor.de/pimoroni-raspberry-pi-pico-display-pack)
Battery | 1x | 3,7V 1200mAh LiPo battery, JST-PH Connector | Eckstein <br>[ZB07002](https://eckstein-shop.de/LiPoAkkuLithium-IonPolymerBatterie32C7V1200mAhJST-PHConnector)
Charger | 1x | e.g. Adafruit Micro Lipo w/MicroUSB Jack - USB LiIon/LiPoly charger | Exp-Tech <br>[EXP-R15-414](https://www.exp-tech.de/zubehoer/batterien-akkus/lipo-charger/5869/adafruit-micro-lipo-w/microusb-jack-usb-liion/lipoly-charger)
Servo motors | 3x | Tower Pro MG90 or compatible micro servo |
Distance sensors | 3x | Pololu Distance Sensor <br> w/ Pulse Width Output 50cm | Exp-Tech <br>[EXP-R25-1516](https://www.exp-tech.de/sensoren/lidar/10254/pololu-distance-sensor-w/pulse-width-output-50cm)

Weiter zu [Erweiterungen & Modifikationen](https://github.com/teuler/robotling2/wiki/Erweiterungen-&-Modifikationen)  
