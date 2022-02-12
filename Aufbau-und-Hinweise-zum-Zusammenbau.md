## Aufbau

Wegen der [einfachen Mechanik](https://github.com/teuler/robotling2/wiki/Mechanik), benötigt das Design bis auf die 3D-gedruckten Teile nur die Servos, Kugellager (an den Stellen, an denen sich Plastikteile gegeneinander bewegen), einen Akku und eine einfache Platine mit Pico-Controller. In der Standardversion ist außerdem ein kleines OLED-Display, auf dem der Zustand des Roboters angezeigt wird, sowie drei vorne montierte Abstandssensoren vorgesehen. 

Eine komplette Liste der Teile findet man [hier](https://github.com/teuler/robotling2/wiki/Elektronik,-Platine,-und-Teile#teile-); Alternativen sind unter [Modifikation](https://github.com/teuler/robotling2/wiki/Erweiterungen-&-Modifikationen) aufgeführt. 

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Abb_Mechanik_2.png" alt="Drawing" width="720"/>](https://github.com/teuler/robotling2/blob/main/pictures/Abb_Mechanik_2.png)

## Hinweise zum Zusammenbau

### Verkabelung
Die Servokabel fädelt man von unten durch das zentrale Loch in der Grundplatte; wenn man dann die Anschlüsse für die Servos unten an die Platine angelötet, liegt fast die ganze Verkabelung innen. Das Kabel um Akku führe ich außen herum, da man den Akku leicht wechseln können muss.

### 3D-Druck
Alle `.stl`-Dateien sind (nun) so orientiert, wie sie gedruckt werden sollen. Manche Teile (Überhang) benötigen Support. Ich habe einen [Dremel 3D45](https://www.dremel.com/de/de/p/dremel-digilab-3d45-3d-drucker-3d45-01-v724) verwendet (Standard-Einstellungen "Medium Quality - 0.2 mm; gradual infill") und als Druckfilament ECO-ABS. PLA funktioniert in der Regel auch; mein Eindruck ist allerdings, dass die Teile spröder sind und man vorsichtiger sein muss, wenn man Teile etwas aufbiegt um sie zu montieren.

### Schrauben
An allen Stellen, wo man eine Schraube durch stecken kann, werden M3 Nylonschrauben mit Muttern verwendet - außer bei der Montage der Platine, wo man M2 Metall-Durchsteckschrauben mit Mutter benötigt. Dort, wo etwas in einen Kunstoffblock verschraubt wird (z.B. die Servos), benötigt man kleine Einzugschrauben; hier verwende ich die Schrauben, die üblicherweise mit Servos geliefert werden. Für das "Scharnier" am Sensorarm verwende ich eine M4 Metallschraube mit Mutter.

### Lagerung der Beine
Vorne unten (links und rechts) sowie hinten oben und unten (links und rechts) müssen Rillenkugellager ([6 x 3 x 2,5 mm MR63ZZ](https://www.amazon.de/gp/product/B07BG96MH9/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)) eingesetzt werden, damit die Beine gut sitzen und sich leicht bewegen lassen.

### Länge der Verbindungsstange
Die Vorder- und Hinterbeine einer Seite sind unten mit einer [Stange](https://github.com/teuler/robotling2/blob/main/printed_parts/bar_medium.stl) verbunden, um sie gemeinsam mit einem Servo zu bewegen. Es gibt drei verschieden lange Stangen; je nach Stangenlänge, ist die Grundstellung der Beine etwas anders (eher rechtwinklig zu den Seiten oder etwas nach vorne und hinten angewinkelt. Welche Stange man wählt, ist Geschmackssache; allerdings gilt: je länger die Stange, desto mehr wird der Bewegungsspielraum der Beine eingeschränkt.

### Füße
Damit die Füße weniger rutschen, kann man ein kurzes Stück Schrumpfschlauch überstülpen (Tipp von *Carsten Wartmann*) oder alternativ "Gummischuhe" verwenden (z.B. [diese](https://www.amazon.de/gp/product/B07VC4MV21/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&th=1); Tipp von _Carsten Otto_).

    Wie ist die Kabelführung gedacht. Einige Öffnungen in den gedruckten Teilen lassen den Schluss zu, hier gibt es ein Konzept, leider bin ich nicht dahinter gekommen.
    Welche Positionen sind mit Muttern zu sichern, welche halten so.
    Welche Kugellager werden verwendet. (10 stücke MR63ZZ Mini Kugellager doppelt geschirmt Lager für 3D Drucker Modell 3x6x2,5mm : Amazon.de: Baumarkt)
    Wie werden die Servos eingerichtet
    Ein kurzer Hinweis zum Stemma QT Stecker für die Neulinge
    Druckhinweise für den 3D-Druck (welche Lage, Support etc.)

 

Auch ohne diese Hinweise konnte ich das Krabbeltier gut zum Laufen bringen.

 




Weiter zu [Elektronik, Platine und Teile](https://github.com/teuler/robotling2/wiki/Electronik,-Platine,-und-Teile)  