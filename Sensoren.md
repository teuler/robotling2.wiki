Am vorderen Ende der [Platine](https://github.com/teuler/robotling2/wiki/Electronics,-PCB-and-parts#Electronics_Overview) befindet sich der [Sensorport](https://github.com/teuler/robotling2/wiki/Electronics,-PCB-and-parts#Electronics_Connectors), welcher Spannung (5V und 3.3V), Erde (GND) und verschiedene Microcontroller-Pins für den Anschluss z.B. von Sensoren bereitstellt. Im Folgenden wird beschrieben, wie man unterschiedliche Sensoren anschließen kann.

Abb. 3.1 - Anschlussleiste|
:--|
[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Abb_Anschlussleiste.png" alt="Drawing" width="880"/>](https://github.com/teuler/robotling2/blob/main/pictures/Abb_Anschlussleiste.png) |

> **Anmerkung**: _Die Verwendung der Pins ist flexibler, als die Beschriftung den Anschein hat. Das liegt daran, dass die Zuordnung von Funktionalität (I2C, SPI, PWM, etc.) und Pin nicht starr festgelegt ist und sich weitgehend flexibel (aber auch nicht beliebig) [konfigurieren](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html) lässt. Zum Beispiel können nicht nur die mit RX,TX bezeichneten Pins für eine serielle Schnittstelle (UART) verwendet werden, sondern auch die Pins SC,SD, die eigentlich für den I2C-Bus vorgesehen sind._

Am hinteren Ende der Platine kann eine [STEMMA-QT](https://learn.adafruit.com/introducing-adafruit-stemma-qt/what-is-stemma-qt)-Buchse aufgelötet werden, die den I2C-Bus für [andere Sensoren](#Other) zur Verfügung stellt.

- [Distanzsensoren](#Distance)
- [Andere Sensoren](#Other)

## Distanzsensoren<a name="Distance"></a>

In der aktuellen Version sind drei vorne montierte Abstandssensoren vorgesehen. Sie sind schräg nach unten ausgerichtet und messen den Abstand zum Boden. Durch diese Anordnung können nicht nur Hindernisse erkannt werden, sondern auch Tischkanten. Alles was im Bereich von etwa 5-20 cm gemessen wird, wird als sichere, begehbare Fläche betrachtet; kleinere Abstände werden als Hindernisse interpretiert, größere als Kanten.

Verschiedene Typen von Sensoren kommen hierfür in Frage. Am [Sensorport](https://github.com/teuler/robotling2/wiki/Electronics,-PCB-and-parts#Electronics_Connectors) gibt es 3 Pins, die als analoge Eingänge benutzt werden können; d.h. hier kommen z.B. die klassischen Sharp-Infrarotsensoren in Frage, die ein eine abstandsabhängige Spannung ausgeben. 

### Time-of-flight-Sensoren

"Time-of-flight"-Sensoren messen den Abstand über die Laufzeit eines kurzen Infrarotpulses. Diese Sensoren gibt es in verschiedenen Ausführungen, die sich meist im Messbereich, der Messgenauigkeit und dem Ausgangssignal unterscheiden. 

Die **Sensoren des Typs [irs16a](https://www.pololu.com/product/4064) von Pololu** messen Distanzen bis zu 50 cm und geben diese über die Pulsbreite eines digitalen Signals zurück. Sie benötigen jeweils nur einen digitalen Pin, was wertvolle Analogpins spart - von denen hat der Pico nur 3 verfügbar. 
Die Verkabelung ist unten gezeigt: Das rote Kabel geht von 5V zum VCC-Pin des rechten Sensors, und von dort aus gehen Drahtbrücken zu den VCC-Pins der beiden anderen Sensoren. Das schwarze Kabel (GND) ist in analoger Weise verdrahtet. Die 3 weißen Kabel gehen zum jeweiligen Ausgangspin der Sensoren. Sie sind an D0, RX und TX angeschlossen, die als digitale Eingänge konfiguriert werden. Die STL-Datei für den entsprechenden Halter findet man [hier](xxx).

Abb. 3.2 - "Time-of-flight Distanzsensoren|
:--|
[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Abb_tof.png" alt="Drawing" width="880"/>](https://github.com/teuler/robotling2/blob/main/pictures/Abb_tof.png) |

Eine elegante Lösung bieten "time-of-flight"-Sensoren für den I2C-Bus, wie z.B. **Sensoren des Typs [v15310x](https://www.az-delivery.de/products/vl53l0x-time-of-flight-tof-laser-abstandssensor?variant=32344531402848)** - hier spart man einen Pin am Sensorport. 
Diese Lösung hat **Carsten Otto** beigesteuert, der auch den entsprechenden [MicroPython-Code](xx) und die STL-Datei für den [Halter](https://github.com/teuler/robotling2/blob/main/printed_parts/mods_c_otto/ToF%20Sensor.stl) entwickelt hat.


## Andere Sensoren<a name="Other"></a>

Die 4-Pin [STEMMA-QT-Buchse](https://learn.adafruit.com/introducing-adafruit-stemma-qt/what-is-stemma-qt) stellt den I2C-Bus (SDA, SCL) sowie 3.3V und GND für den Anschluss von Breakout-Boards zur Verfügung. Für diesen von Adafruit standardisierten Anschluss gibt es eine Reihe von Gadgets, darunter praktisch alle möglichen Arten von Sensoren.

Bei der [CO2-Wächterversion](https://github.com/teuler/robotling2/wiki/CO2-W%C3%A4chter) des Roboters, wird hier das [SCD41-Breakout](https://shop.pimoroni.com/products/scd41-co2-sensor-breakout?variant=39652270833747) mit dem kombinierten CO2/Temperatur /Luftfeuchtesensor angeschlossen.

---
Weiter zu [Demo](https://github.com/teuler/robotling2/wiki/Demo)  