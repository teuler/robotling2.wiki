- [Übersicht](#Electronics_Overview)
- [Anschlüsse](#Electronics_Connectors)
- [Platine (PCB)](#Electronics_PCB)

## Übersicht <a name="Electronics_Overview"></a>

[*Sensorport*](https://github.com/teuler/robotling2/wiki/Sensoren) (Sensor connector, links im Bild) und STEMMA-Anschluss (rechts im Bild) dienen dem Anschluss verschiedener Sensoren. Der *Reset button* löst einen Reboot des Pico aus. 

Die Spannung vom LiPo-Akku wird auf 5V stabilisiert (5V step-up regulator). Die Platine hat keinen LiPo-Charger, daher soll der MOSFET (Q1) verhindern, dass Strom vom USB-Anschluss in den Akku fließt, wenn beide an das Board angeschlossen sind. Die Details hierzu sind auf den Seiten 19-20 des ["Raspberry Pi Pico Datasheet" PDFs](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#raspberry-pi-pico) erklärt.

Abb. 3.1 - Oberseite (ohne Display; siehe Ausschnitt) |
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
**J2** | Sockel für ein 5V step-up Spannungswandler-Modul (Pololu U1V10F5), das die 5V-Versorgung des Boards übernimmt. <br> [<img align="left" src="https://github.com/teuler/robotling/blob/master/pictures/warnung.png" alt="Drawing" width="32"/>](https://github.com/teuler/robotling/blob/master/pictures/warnung.png) **ACHTUNG**: __Das Modul ist nicht mehr verfügbar. Ein fast gleichwertiger Ersatz ist das Modul [U3V16F5](https://shop.pimoroni.com/products/step-up-voltage-regulator-1?variant=40494325203027). Dort sind aber die Pins für VIn und VOut vertauscht, d.h. das Ersatzmodul muss "kopfunter" (=Komponenten zum Board hin) eingesteckt werden!!__ |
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

---
Weiter zu [Sensoren](https://github.com/teuler/robotling2/wiki/Sensoren)  
