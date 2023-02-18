- [Werkzeuge](https://github.com/teuler/robotling2/wiki/Werkzeuge-und-Material#werkzeuge)
- [Material](https://github.com/teuler/robotling2/wiki/Werkzeuge-und-Material#material)

## Werkzeuge

* [Fritzing](https://fritzing.org/) für den Entwurf der Platine
* [FreeCAD](https://www.freecadweb.org/) für die Konstruktion der 3D-Objekte
* Die Teile wurden auf einem [DigiLab 3D45 3D-Drucker](https://www.dremel.com/de/de/p/dremel-digilab-3d45-3d-drucker-3d45-01-v724) von DREMEL gedruckt. Als Filament habe ich ECO-ABS (im Grunde eine Art von PLA) verwendet.
* Das übliche Werkzeuge (Seitenschneider, Rundzangen, Kabelzange, ein Satz Schraubendreher, etc)
* Eine einfache Lötstation

## Material 

Bezeichnung | | Teil | mögliche Bezugsquelle
:---|:---|:---|:---
| | | 
| ***Elektronikkomponenten***
J1 | 1x | 2x1 RM 2.54 Steckerleiste |
J2, J3, J4, M2 | 4x | 3x1 RM 2.54 Steckerleiste |
M1/3 | 4x | 3x2 RM 2.54 Steckerleiste |
n/a | 2x | 20x1 RM 2.54 Steckerleiste, für Pico-Montage
Sensor port | 1x | 10x2 pin angled male header | Reichelt <br>[MPE 088-2-020](https://www.reichelt.de/stiftleisten-2-54-mm-2x10-gewinkelt-mpe-088-2-020-p119907.html?&trstct=vrt_pdn&nbc=1)
J2 | 1x | Pololu 5V Step-Up Spannungswandler U3V16F5 (Ersatz für den nicht mehr verfügbaren U1V10F5.) <br> ACHTUNG: [Dringend Einbauhinweise beachten!!](https://github.com/teuler/robotling2/wiki/Aufbau-und-Hinweise-zum-Zusammenbau#spannungswander-modul) | Pimoroni <br>[U3V16F5](https://shop.pimoroni.com/products/step-up-voltage-regulator-1?variant=40494325203027)
S1 | 1x | Schalter| Eckstein <br>[AF805](https://eckstein-shop.de/AdafruitBreadboard-friendlySPDTSlideSwitchSchiebeschalter)
S2 | 1x | Taster | 
Q1 | 1x | MOSFET DMG2305UX | Mouser <br>[DMG2305UX](https://www.mouser.de/c/?q=DMG2305UX)
LED1 | 1x | 3-mm LED |
R1, R3, R4 | 3x | 1kΩ
R2, R5, R6 | 3x | 1.5kΩ 
R7, R8 | 2x | 8.2kΩ
R9 | 1x | 220Ω
n/a | 2x | Jumper
n/a | 3x | 3x1 RM 2.54 Buchsenleiste, für die gekürzten Servokabel 
STEMMA QT | 1x | 4 Pin JST SH | 
Microcontroller | 1x | Raspberry Pi Pico | e.g. Reichelt <br>[RASP PI PICO](https://www.reichelt.de/raspberry-pi-pico-rp2040-cortex-m0-microusb-rasp-pi-pico-p295706.html?&trstct=pol_1&nbc=1)
Display | 1x | 1.14" RGB LCD Pico Display Pack (Pimoroni) | e.g. Elektorstore <br>[19762](https://www.elektor.de/pimoroni-raspberry-pi-pico-display-pack)
Akku | 1x | 3,7V 1200mAh LiPo Akku, JST-PH Connector | Eckstein <br>[ZB07002](https://eckstein-shop.de/LiPoAkkuLithium-IonPolymerBatterie32C7V1200mAhJST-PHConnector)
Servomotoren | 3x | Tower Pro MG90 oder kompatible Mikroservos |
Distanzsensoren | 3x | Pololu Distance Sensor <br> w/ Pulse Width Output 50cm | Exp-Tech <br>[EXP-R25-1516](https://www.exp-tech.de/sensoren/lidar/10254/pololu-distance-sensor-w/pulse-width-output-50cm)
| | | 
| ***Mechanische Bauteile***
Bauteile | 1x | Ein kompletter [Bauteile](https://github.com/teuler/robotling2/tree/main/printed_parts) aus dem 3D-Drucker |
Schrauben | | Durchsteckschrauben mit Muttern, [verschiedene Größen](https://github.com/teuler/robotling2/wiki/Aufbau-und-Hinweise-zum-Zusammenbau#schrauben) (M2, M3); kleine Einzugschrauben (z.B. solche, die Servos beiliegen)
Kugellager | 10x | Rillen-Kugellager 6 x 3 x 2,5 mm MR63ZZ | z.B. [Amazon](https://www.amazon.de/gp/product/B07BG96MH9/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
| | | 
| ***Optional (generell)***
Lader für LiPo-Akku | 1x | e.g. Adafruit Micro Lipo w/MicroUSB Jack - USB LiIon/LiPoly charger | Exp-Tech <br>[EXP-R15-414](https://www.exp-tech.de/zubehoer/batterien-akkus/lipo-charger/5869/adafruit-micro-lipo-w/microusb-jack-usb-liion/lipoly-charger)
| | | 
| ***Für CO2-Wächter***
CO2-Sensor | 1x | SCD41-Sensor-Breakout | [Pimoroni](https://shop.pimoroni.com/products/scd41-co2-sensor-breakout?variant=39652270833747)
Mikroservo | 1x | Mikro-Servomotor, ca. 21 x 12 x 7 mm<br>(ggf. muss der [Servohalter](https://github.com/teuler/robotling2/blob/main/printed_parts/servo_holder.stl) angepasst werden) | e.g. [Exp-Tech](https://www.exp-tech.de/motoren/servomotoren/7782/feetech-fs90-micro-servo)
LCD-Display | 1x | 1.54" SPI Farb-LCD (240 x 240 Pixel) | [Pimoroni](https://shop.pimoroni.com/products/1-54-spi-colour-square-lcd-240x240-breakout?variant=39351811702867)

---
Weiter zu [Mechanik](https://github.com/teuler/robotling2/wiki/Mechanik)
  
