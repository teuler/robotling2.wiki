Am vorderen Ende der [Platine](https://github.com/teuler/robotling2/wiki/Electronics,-PCB-and-parts#Electronics_Overview) befindet sich der [Sensorport](https://github.com/teuler/robotling2/wiki/Electronics,-PCB-and-parts#Electronics_Connectors), welcher Spannung (5V und 3.3V), Erde (GND) und verschiedene Microcontroller-Pins für den Anschluss z.B. von Sensoren bereitstellt. Im Folgenden wird beschrieben, wie man unterschiedliche Sensoren anschließen kann.

> **Anmerkung**: _Die Verwendung der Pins ist flexibler, als die Beschriftung den Anschein hat. Das liegt daran, dass die Zuordnung von Funktionalität (I2C, SPI, PWM, etc.) und Pin nicht starr festgelegt ist und sich weitgehend flexibel (aber auch nicht beliebig) [konfigurieren](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html) lässt. Zum Beispiel können nicht nur die mit RX,TX bezeichneten Pins für eine serielle Schnittstelle (UART) verwendet werden, sondern auch die Pins SC,SD, die eigentlich für den I2C-Bus vorgesehen sind._

Am hinteren Ende der Platine kann eine [STEMMA-QT](https://learn.adafruit.com/introducing-adafruit-stemma-qt/what-is-stemma-qt)-Buchse aufgelötet werden, die den I2C-Bus für [andere Sensoren](#Other) zur Verfügung stellt.

- [Distanzsensoren](#Distance)
- [Andere Sensoren](#Other)

## Distanzsensoren<a name="Distance"></a>

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/tof_wiring.png" alt="Drawing" align="right" width="400"/>](https://github.com/teuler/robotling2/blob/main/pictures/tof_wiring.png)
[<img src="https://github.com/teuler/robotling2/blob/main/pictures/IMG_8248.jpg" alt="Drawing" align="right" width="400"/>](https://github.com/teuler/robotling2/blob/main/pictures/IMG_8248.jpg)


In der aktuellen Version sind drei vorne montierte Abstandssensoren vorgesehen. Sie sind schräg nach unten ausgerichtet und messen den Abstand zum Boden. Durch diese Anordnung können nicht nur Hindernisse erkannt werden, sondern auch Tischkanten. Hier werden die relevanten Abstände definiert: Alles was im Bereich 5-20 cm gemessen wird, ist "freie Fläche", kleinere Abstände werden als Hindernisse interpretiert, größere als Kanten.

Verschiedene Typen von Sensoren kommen hierfür in Frage. Am [Sensorport](https://github.com/teuler/robotling2/wiki/Electronics,-PCB-and-parts#Electronics_Connectors) gibt es 3 Pins, die als analoge Eingänge benutzt werden können; d.h. hier kommen z.B. die klassischen Sharp-Infrarotsensoren in Frage, die ein eine abstandsabhängige Spannung ausgeben. 

Eine interessante Alternative sind digitale "time-of-flight"-Sensoren, wie die vom Typ [irs16a](https://www.pololu.com/product/4064) von Pololu. Sie messen Distanzen bis zu 50 cm und geben diese als gepulstes Signal zurück. 

## Andere Sensoren<a name="Other"></a>

Die 4-Pin [STEMMA-QT-Buchse](https://learn.adafruit.com/introducing-adafruit-stemma-qt/what-is-stemma-qt) stellt den I2C-Bus (SDA, SCL) sowie 3.3V und GND für den Anschluss von Breakout-Boards zur Verfügung. Für diesen von Adafruit standardisierten Anschluss gibt es eine Reihe von Gadgets, darunter praktisch alle möglichen Arten von Sensoren.
