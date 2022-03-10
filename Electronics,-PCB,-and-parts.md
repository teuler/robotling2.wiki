- [Übersicht](#Electronics_Overview)
- [Anschlüsse](#Electronics_Connectors)
- [Platine (PCB)](#Electronics_PCB)
- [Teile](#Electronics_Parts)

## Übersicht <a name="Electronics_Overview"></a>

[*Sensorport*](https://github.com/teuler/robotling2/wiki/Sensoren) (Sensor connector, links im Bild) und STEMMA-Anschluss (rechts im Bild) dienen dem Anschluss verschiedener Sensoren. Der *Reset button* löst einen Reboot des Pico aus. 

Die Spannung vom LiPo-Akku wird auf 5V stabilisiert (5V step-up regulator). Die Platine hat keinen LiPo-Charger, daher soll der MOSFET (Q1) verhindern, dass Strom vom USB-Anschluss in den Akku fließt, wenn beide an das Board angeschlossen sind. Die Details hierzu sind auf den Seiten 19-20 des ["Raspberry Pi Pico Datasheet" PDFs](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#raspberry-pi-pico) erklärt.

> Hinweis: _Die Bilder zeigen die Platinenversion v0.2, die sich leicht von der aktuellen Version v0.4 unterscheidet (siehe [unten](https://github.com/teuler/robotling2/wiki/Electronics-and-PCB#pcb))._

Oberseite (ohne Display; siehe Auschnitt):

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Robotling2_board_v1_a_tn.jpg" alt="Drawing" width="720"/>](https://github.com/teuler/robotling2/blob/main/pictures/Robotling2_board_v1_a_tn.jpg)

Unterseite mit Pico montiert:

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Robotling2_board_v1_b_tn.jpg" alt="Drawing" width="720"/>](https://github.com/teuler/robotling2/blob/main/pictures/Robotling2_board_v1_b_tn.jpg)

## Anschlüsse <a name="Electronics_Connectors"></a>

Anschluss | Beschreibung | MicroPython
|:---|:---|:---
**J1** | Batterieanschluss (e.g. LiPo-Akku) |
**J2** | Sockel für [5V step-up Spannungswandler](https://www.pololu.com/product/2564) module, which supplies all 5V functions on the board. |
**J3** | Auswahl der Spannungsquelle für den Pico. In der Platinensansicht (siehe unten): Jumperstellung `[oo]o` verbindet den Pico mit dem 5V-Spannungswandler, `o[oo]` verbindet den Pico direkt mit der Batterie |
**J4** | Erweiterungsanschluss mit `D9`, 5V und Erde (GND) | 
**M1,2,3** | Anschlüsse für Servos 1, 2 und 3; `D` bezeichnet den digitalen Pin (normalerweise das gelbe Kabel) |
**Sensorport** | Von oben links nach unten rechts: |
<br> | UART-Kanal 1 <br>I²C <br>Analog-in Kanal 0 <br>Analog-in Kanal 1 <br>Digitaler I/O-Pin <br>Analog-in Kanal 2 | `D4`(rx),`D5`(tx) <br>`D0`(sda),`D1`(scl) <br>`D26`(ADC0) <br>`D27`(ADC1) <br>`D3`,`D22` <br>`D28`(ADC2) |

## Platine (PCB) <a name="Electronics_PCB"></a>

Die aktuelle Version ist v0.4, wie hier gezeigt:

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/robotling2_v4_Leiterplatte.png" alt="Drawing" width="720"/>](https://github.com/teuler/robotling2/blob/main/pictures/robotling2_v4_Leiterplatte.png)

* __v0.4 - Minor revisions__
  - Pin 22 am Sensorport
  - Pin 9 verfügbar via 3-Pin Erweiterungsanschluss (mit GND und 5V), z.B. für einen NeoPixel (bisher nicht getestet)
* __v0.3 - Minor revisions__
  - Servo verwendet nun Pin 21 statt Pin 9, da Pin 9 beeinträchtig wird, wenn das Display angeschlossen ist (siehe [hier](https://github.com/pimoroni/pimoroni-pico/issues/119))
  - Ein neuer Jumper (J3) erlaubt es, die Spannungsquelle für den Pico zu wählen - direkt aus der Batterie/dem Akku oder über den 5V-Spannungswandler. Powering directly from the battery had the disadvantage that the voltage may not be as stable (e.g. when the servos start), so reboots occurred.
* __v0.2 - Initial release__

Translated with www.DeepL.com/Translator (free version)