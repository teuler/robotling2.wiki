- [Distanzsensoren](#Distance)
- [Andere Sensoren](#Other)

## Distanzsensoren<a name="Distance"></a>

In der aktuellen Version sind drei vorne montierte Abstandssensoren vorgesehen. Sie sind schräg nach unten ausgerichtet und messen den Abstand zum Boden. Durch diese Anordnung können nicht nur Hindernisse erkannt werden, sondern auch Tischkanten. Hier werden die relevanten Abstände definiert: Alles was im Bereich 5-20 cm gemessen wird, ist "freie Fläche", kleinere Abstände werden als Hindernisse interpretiert, größere als Kanten.

Verschiedene Typen von Sensoren kommen hierfür in Frage. Am [Sensorport](https://github.com/teuler/robotling2/wiki/Electronics,-PCB-and-parts#Electronics_Connectors) gibt es 3 Pins, die als analoge Eingänge benutzt werden können; d.h. hier kommen z.B. die klassischen Sharp-Infrarotsensoren in Frage, die ein eine abstandsabhängige Spannung ausgeben. 

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/tof_wiring.png" alt="Drawing" width="400"/>](https://github.com/teuler/robotling2/blob/main/pictures/tof_wiring.png)

Eine interessante Alternative sind digitale "time-of-flight"-Sensoren, wie die vom Typ [irs16a](https://www.pololu.com/product/4064) von Pololu. Sie messen Distanzen bis zu 50 cm und geben diese als gepulstes Signal zurück. 

## Andere Sensoren<a name="Other"></a>

Am hinteren Ende der [https://github.com/teuler/robotling2/wiki/Electronics,-PCB-and-parts#Electronics_Overview](Platine) - gegenüber vom Sensorport - kann eine [STEMMA-Buchse](https://learn.adafruit.com/introducing-adafruit-stemma-qt) aufgelötet werden. Für diesen standartisierten Anschluss gibt es eine Reihe von 
