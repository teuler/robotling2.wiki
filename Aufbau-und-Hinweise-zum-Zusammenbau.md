* [Aufbau](https://github.com/teuler/robotling2/wiki/Aufbau-und-Hinweise-zum-Zusammenbau#aufbau)
* [Hinweise zum Zusammenbau](https://github.com/teuler/robotling2/wiki/Aufbau-und-Hinweise-zum-Zusammenbau#hinweise-zum-zusammenbau)

## Aufbau

Wegen der [einfachen Mechanik](https://github.com/teuler/robotling2/wiki/Mechanik) (__Abb. 2.1__), benötigt das Design bis auf die 3D-gedruckten Teile nur die Servos, Kugellager (an den Stellen, an denen sich Plastikteile gegeneinander bewegen), einen Akku und eine einfache Platine mit Pico-Controller. In der Standardversion ist außerdem ein kleines OLED-Display, auf dem der Zustand des Roboters angezeigt wird, sowie drei vorne montierte Abstandssensoren vorgesehen. 

Eine komplette Liste der Teile findet man [hier](https://github.com/teuler/robotling2/wiki/Elektronik,-Platine,-und-Teile#Electronics_Parts); Alternativen sind unter [Modifikation](https://github.com/teuler/robotling2/wiki/Erweiterungen-&-Modifikationen) und [Sensoren](https://github.com/teuler/robotling2/wiki/Sensoren) genannt. 

Abb. 2.1 - Übersicht |
:--|
[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Abb_Mechanik_2.png" alt="Drawing" width="880"/>](https://github.com/teuler/robotling2/blob/main/pictures/Abb_Mechanik_2.png) |

## Hinweise zum Zusammenbau

### 3D-Druck
Alle `.stl`-Dateien sind (nun) so orientiert, wie sie gedruckt werden sollen. Folgende Teile benötigen Support: `rear_bottom.stl`, `rear_bottom_lipo1000.stl`, `board_carrier.stl`, `sensor_adapter_tof_pololu.stl` und `front_bottom.stl`.

Ich habe einen [Dremel 3D45](https://www.dremel.com/de/de/p/dremel-digilab-3d45-3d-drucker-3d45-01-v724) verwendet (Standard-Einstellungen "Medium Quality - 0.2 mm; gradual infill") und als Druckfilament ECO-ABS. PLA funktioniert in der Regel auch; mein Eindruck ist allerdings, dass die Teile spröder sind und man vorsichtiger sein muss, wenn man Teile etwas aufbiegt um sie zu montieren.

### Schrauben
An allen Stellen, wo man eine Schraube durchstecken kann, werden M3 Durchsteckschrauben (d.h. Maschinenschrauben mit Mutter) - außer bei der Montage der Platine, wo man M2 Durchsteckschrauben benötigt. Dort, wo etwas in einen Kunststoffblock verschraubt wird (z.B. die Servos), benötigt man kleine Einzugschrauben; hier verwende ich die Schrauben, die üblicherweise mit Servos geliefert werden. Für das "Scharnier" am Sensorarm verwende ich ebenfalls kleine Einzugschrauben.

### Lagerung der Beine
Vorne unten (links und rechts) sowie hinten oben und unten (links und rechts) müssen Rillenkugellager ([6 x 3 x 2,5 mm MR63ZZ](https://www.amazon.de/gp/product/B07BG96MH9/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)) eingesetzt werden, damit die Beine gut sitzen und sich leicht bewegen lassen.

### Montage der Servohörner
Die Servohörner sollten so aufgesteckt werden, dass sie in der Neutralstellung des jeweiligen Beinpaares möglichst genau in der Mitte des Servobereichs sitzen. 

### Länge der Verbindungsstange
Die Vorder- und Hinterbeine einer Seite sind unten mit einer [Stange](https://github.com/teuler/robotling2/blob/main/printed_parts/bar_medium.stl) verbunden, um sie gemeinsam mit einem Servo zu bewegen. Es gibt drei verschieden lange Stangen; je nach Stangenlänge, ist die Grundstellung der Beine etwas anders (eher rechtwinklig zu den Seiten oder etwas nach vorne und hinten angewinkelt). Welche Stange man wählt, ist Geschmackssache; allerdings gilt: je länger die Stange, desto mehr wird der Bewegungsspielraum der Beine eingeschränkt. Auch hier sollten Rillenkugellager verwendet werden.

### Füße
Damit die Füße weniger rutschen, kann man ein kurzes Stück Schrumpfschlauch überstülpen (Tipp von *Carsten Wartmann*) oder alternativ "Gummischuhe" verwenden (z.B. [diese](https://www.amazon.de/gp/product/B07VC4MV21/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&th=1); Tipp von _Carsten Otto_).

### Spannungswander-Modul
[<img align="left" src="https://github.com/teuler/robotling/blob/master/pictures/warnung.png" alt="Drawing" width="32"/>](https://github.com/teuler/robotling/blob/master/pictures/warnung.png)
**WARNUNG**: _Der Sockel `J2` wurde für das 5V step-up Spannungswandler-Modul Pololu U1V10F5 entworfen. Das Modul ist aber nicht mehr verfügbar. Ein fast gleichwertiger Ersatz ist das Modul [U3V16F5](https://shop.pimoroni.com/products/step-up-voltage-regulator-1?variant=40494325203027). Dort sind aber die Pins für `VIn` und `VOut` vertauscht, d.h. das Ersatzmodul muss "kopfunter" (=Komponenten zum Board hin) eingesteckt werden!!_

### Verkabelung
Das Kabel des mittleren Servos führt man rechts (von hinten gesehen) durch das Loch in der Grundplatte zunächst nach unten. Nun kann man alle drei Servokabel von unten durch das zentrale Loch in der Grundplatte nach oben fädeln; wenn man dann die Anschlüsse für die Servos unten an die Platine angelötet hat, liegt fast die ganze Verkabelung innen. Das Kabel vom Akku führe ich allerdings außen herum, da man den Akku leicht wechseln können muss. Je nach Kabellänge, muss man diese etwas kürzen.

---
Weiter zu [Elektronik und Platine](https://github.com/teuler/robotling2/wiki/Elektronik-und-Platine)
