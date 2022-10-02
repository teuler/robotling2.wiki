- [Übersicht](#Electronics_Overview)
- [Anschlüsse](#Electronics_Connectors)
- [Platine (PCB)](#Electronics_PCB)
- [Werkzeuge](https://github.com/teuler/robotling2/wiki/Elektronik,-Platine,-und-Teile#werkzeuge)
- [Material](https://github.com/teuler/robotling2/wiki/Elektronik,-Platine,-und-Teile#material)

## Übersicht <a name="Electronics_Overview"></a>

[*Sensorport*](https://github.com/teuler/robotling2/wiki/Sensoren) (Sensor connector, links im Bild) und STEMMA-Anschluss (rechts im Bild) dienen dem Anschluss verschiedener Sensoren. Der *Reset button* löst einen Reboot des Pico aus. 

Die Spannung vom LiPo-Akku wird auf 5V stabilisiert (5V step-up regulator). Die Platine hat keinen LiPo-Charger, daher soll der MOSFET (Q1) verhindern, dass Strom vom USB-Anschluss in den Akku fließt, wenn beide an das Board angeschlossen sind. Die Details hierzu sind auf den Seiten 19-20 des ["Raspberry Pi Pico Datasheet" PDFs](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#raspberry-pi-pico) erklärt.

Abb. 3.1 - Oberseite (ohne Display; siehe Auschnitt) |
:--|
[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Robotling2_board_v1_a_tn.jpg" alt="Drawing" width="880"/>](https://github.com/teuler/robotling2/blob/main/pictures/Robotling2_board_v1_a_tn.jpg) |

Abb. 3.2 - Unterseite, mit Pico montiert |
:--|
[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Robotling2_board_v1_b_tn.jpg" alt="Drawing" width="880"/>](https://github.com/teuler/robotling2/blob/main/pictures/Robotling2_board_v1_b_tn.jpg) |

> Hinweis: _Die Bilder zeigen die Platinenversion v0.2, die sich leicht von der aktuellen Version v0.4 unterscheidet (siehe [unten](https://github.com/teuler/robotling2/wiki/Electronics-and-PCB#pcb))._

## Anschlüsse <a name="Electronics_Connectors"></a>

Anschluss | Beschreibung | MicroPython
|:---|:---|:---
**J1** | Batterieanschluss (e.g. LiPo-Akku) |
**J2** | Sockel für [5V step-up Spannungswandler](https://www.pololu.com/product/2564) module, which supplies all 5V functions on the board. |
**J3** | Auswahl der Spannungsquelle für den Pico. In der Platinensansicht (siehe unten): Jumperstellung  `[oo]o` verbindet den Pico mit dem 5V-Spannungswandler, `o[oo]` verbindet den Pico direkt mit der Batterie |
**J4** | Erweiterungsanschluss mit `D9`, 5V und Erde (GND) | 
**M1,2,3** | Anschlüsse für Servos 1, 2 und 3; `D` bezeichnet den digitalen Pin (normalerweise das gelbe Kabel) |
**Sensorport** | Von oben links nach unten rechts: |
<br> | UART-Kanal 1 <br>I²C <br>Analog-in Kanal 0 <br>Analog-in Kanal 1 <br>Digitaler I/O-Pin <br>Analog-in Kanal 2 | `D4`(rx),`D5`(tx) <br>`D0`(sda),`D1`(scl) <br>`D26`(ADC0) <br>`D27`(ADC1) <br>`D3`,`D22` <br>`D28`(ADC2) |

## Platine (PCB) <a name="Electronics_PCB"></a>

Abb. 3.3 - Platine (v0.4) |
:--|
[<img src="https://github.com/teuler/robotling2/blob/main/pictures/robotling2_v4_Leiterplatte.png" alt="Drawing" width="880"/>](https://github.com/teuler/robotling2/blob/main/pictures/robotling2_v4_Leiterplatte.png)

* __v0.4 - Minor revisions__
  - Pin 22 am Sensorport
  - Pin 9 verfügbar via 3-Pin Erweiterungsanschluss (mit GND und 5V), z.B. für einen NeoPixel (bisher nicht getestet)
* __v0.3 - Minor revisions__
  - Servo verwendet nun Pin 21 statt Pin 9, da Pin 9 beeinträchtig wird, wenn das Display angeschlossen ist (siehe [hier](https://github.com/pimoroni/pimoroni-pico/issues/119))
  - Ein neuer Jumper (J3) erlaubt es, die Spannungsquelle für den Pico zu wählen - direkt aus der Batterie/dem Akku oder über den 5V-Spannungswandler. Die Spannungsversorgung direkt vom Akku hatte den Nachteil, dass die Spannung u.U. nicht so stabil ist (z.B., wenn die Servos starten), so dass es zu Reboots kam.
* __v0.2 - Initial release__

## Werkzeuge

* [OpenSCAD](http://openscad.org/) für die Konstruktion der 3D-Objekte mittels Skriptsprache.
* [Thonny](https://thonny.org/) oder [Atom](https://github.com/atom/atom) mit dem [`pymakr`-Plugin](https://docs.pycom.io/pybytes/pymakr-online/) als Entwicklungsumgebung für [MicroPython](https://micropython.org/)
* Die Prototypen der Teile wurden auf einem [DigiLab 3D45 3D-Drucker](https://www.dremel.com/de/de/p/dremel-digilab-3d45-3d-drucker-3d45-01-v724) von DREMEL gedruckt. Als Filament habe ich ECO-ABS (im Grunde eine Art von PLA) verwendet.

## Material 

Bezeichnung | | Teil | mögliche Bezugsquelle
:---|:---|:---|:---
| | | 
*Elektronikkomponenten*
J1 | 1x | 2x1 pin male header |
J3, J4, M1-3 | 5x | 3x1 pin male headers |
Sensor port | 1x | 10x2 pin angled male header | Reichelt <br>[MPE 088-2-020](https://www.reichelt.de/stiftleisten-2-54-mm-2x10-gewinkelt-mpe-088-2-020-p119907.html?&trstct=vrt_pdn&nbc=1)
J2 | 1x | Pololu 5V Step-Up Spannungswandler U1V10F5 | Eckstein <br>[PO2564](https://eckstein-shop.de/Pololu5VStep-UpSpannungsreglerU1V10F5)
S1 | 1x | Schalter| Eckstein <br>[AF805](https://eckstein-shop.de/AdafruitBreadboard-friendlySPDTSlideSwitchSchiebeschalter)
S2 | 1x | Taster | 
Q1 | 1x | MOSFET DMG2305UX | Mouser <br>[DMG2305UX](https://www.mouser.de/c/?q=DMG2305UX)
LED1 | 1x | 3-mm LED |
R1, R3, R4 | 3x | 1kΩ
R2, R5, R6 | 3x | 1.5kΩ 
R7, R8 | 2x | 8.2kΩ
R9 | 1x | 220Ω
Microcontroller | 1x | Raspberry Pi Pico | e.g. Reichelt <br>[RASP PI PICO](https://www.reichelt.de/raspberry-pi-pico-rp2040-cortex-m0-microusb-rasp-pi-pico-p295706.html?&trstct=pol_1&nbc=1)
Display | 1x | 1.14" RGB LCD Pico Display Pack (Pimoroni) | e.g. Elektorstore <br>[19762](https://www.elektor.de/pimoroni-raspberry-pi-pico-display-pack)
Akku | 1x | 3,7V 1200mAh LiPo Akku, JST-PH Connector | Eckstein <br>[ZB07002](https://eckstein-shop.de/LiPoAkkuLithium-IonPolymerBatterie32C7V1200mAhJST-PHConnector)
Servomotoren | 3x | Tower Pro MG90 oder kompatible Mikroservos |
Distanzsensoren | 3x | Pololu Distance Sensor <br> w/ Pulse Width Output 50cm | Exp-Tech <br>[EXP-R25-1516](https://www.exp-tech.de/sensoren/lidar/10254/pololu-distance-sensor-w/pulse-width-output-50cm)
| | | 
*Mechanische Bauteile*
Bauteile | 1x | Ein kompletter [Bauteile](https://github.com/teuler/robotling2/tree/main/printed_parts) aus dem 3D-Drucker |
Schrauben | | Durchsteckschrauben mit Muttern, [verschiedene Größen](https://github.com/teuler/robotling2/wiki/Aufbau-und-Hinweise-zum-Zusammenbau#schrauben) (M2, M3); kleine Einzugschrauben (z.B. solche, die Servos beiliegen)
Kugellager | 10x | Rillen-Kugellager 6 x 3 x 2,5 mm MR63ZZ | z.B. [Amazon](https://www.amazon.de/gp/product/B07BG96MH9/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
| | | 
*Optional*
Lader für LiPo-Akku | 1x | e.g. Adafruit Micro Lipo w/MicroUSB Jack - USB LiIon/LiPoly charger | Exp-Tech <br>[EXP-R15-414](https://www.exp-tech.de/zubehoer/batterien-akkus/lipo-charger/5869/adafruit-micro-lipo-w/microusb-jack-usb-liion/lipoly-charger)
STEMMA QT | 1x | 4 Pin JST SH | 


Weiter zu [Sensoren](https://github.com/teuler/robotling2/wiki/Sensoren)  
