## Aufbau

Wegen der [einfachen Mechanik](https://github.com/teuler/robotling2/wiki/Mechanik), benötigt das Design bis auf die 3D-gedruckten Teile nur die Servos, Kugellager (an den Stellen, an denen sich Plastikteile gegeneinander bewegen), einen Akku und eine einfache Platine mit Pico-Controller. In der Standardversion ist außerdem ein kleines OLED-Display, auf dem der Zustand des Roboters angezeigt wird, sowie drei vorne montierte Abstandssensoren vorgesehen. 

Eine komplette Liste der Teile findet man [hier](https://github.com/teuler/robotling2/wiki/Elektronik,-Platine,-und-Teile#teile-); Alternativen sind unter [Modifikation](https://github.com/teuler/robotling2/wiki/Erweiterungen-&-Modifikationen) aufgeführt. 

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Abb_Mechanik_2.png" alt="Drawing" width="720"/>](https://github.com/teuler/robotling2/blob/main/pictures/Abb_Mechanik_2.png)

## Hinweise zum Zusammenbau

### Lagerung der Beine
Vorne unten (links und rechts) sowie hinten oben und unten (links und rechts) müssen Rillenkugellager ([6 x 3 x 2,5 mm MR63ZZ](https://www.amazon.de/gp/product/B07BG96MH9/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)) eingesetzt werden, damit die Beine gut sitzen und sich leicht bewegen lassen.

### Länge der Verbindungsstange
Die Vorder- und Hinterbeine einer Seite sind unten mit einer [Stange](https://github.com/teuler/robotling2/blob/main/printed_parts/bar_medium.stl) verbunden, um sie gemeinsam mit einem Servo zu bewegen. Es gibt drei verschieden lange Stangen; je nach Stangenlänge, ist die Grundstellung der Beine etwas anders (eher rechtwinklig zu den Seiten oder etwas nach vorne und hinten angewinkelt. Welche Stange man wählt, ist Geschmackssache; allerdings gilt: je länger die Stange, desto mehr wird der Bewegungsspielraum der Beine eingeschränkt.

### Füße
Damit die Füße weniger rutschen, kann man ein kurzes Stück Schrumpfschlauch überstülpen (Tipp von *Carsten Wartmann*) oder alternativ "Gummischuhe" verwenden (z.B. [diese](https://www.amazon.de/gp/product/B07VC4MV21/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&th=1); Tipp von _Carsten Otto_).

Der Wechsel des Displays (Coolwell Waveshare 1.14inch LCD Display Module for Raspberry Pi Pico, Embedded ST7789 Driver, 65K RGB Colors, 240×135 Pixels, Using SPI Bus: Amazon.de: Computer & Zubehör) erzwang ein paar Änderungen auf dem PCB, dies habe ich auf dem bestehenden PCB durch geführt, die entsprechenden Leitungen habe ich aufgetrennt und mit einem Draht an die richtige Position am RPI Pico geführt. Um das Display noch gut stecken zu können und Platz für die Modifikationen zu haben wurden lange Pfostenverbinder (POPESQ® 5 Stk. x Stiftleiste 2.54mm 40 polig Ausschneidbar Gerade Lang #A2704 : Amazon.de: Computer & Zubehör) verwendet, allerdings rutschte dadurch der Pico 3 mm tiefer, dies habe ich durch eine Adapterplatte korrigiert, so dass der Stecker wieder passte.

 
 

Abstandssensoren: VL53L0X Time-of-Flight (ToF) Laser Abstandssensor kompatibel mit Ardui – AZ-Delivery

DC/DC-Wandler: MT3608 DC-DC Netzteil Adapter Step up Modul – AZ-Delivery

Servomotoren: MG90S Micro Servomotor kompatibel mit Arduino – AZ-Delivery (! Fehlerteufel, es sind 180° Servos)

 

Für das Wiki wären folgende Hinweise für mich hilfreich gewesen:

    Mit welchen Schrauben erfolgen die Verbindungen (M2 habe ich jetzt verwendet, bis auf 4 * M3)
    Wie ist die Kabelführung gedacht. Einige Öffnungen in den gedruckten Teilen lassen den Schluss zu, hier gibt es ein Konzept, leider bin ich nicht dahinter gekommen.
    Welche Positionen sind mit Muttern zu sichern, welche halten so.
    Welche Kugellager werden verwendet. (10 stücke MR63ZZ Mini Kugellager doppelt geschirmt Lager für 3D Drucker Modell 3x6x2,5mm : Amazon.de: Baumarkt)
    Wie werden die Servos eingerichtet
    Ein kurzer Hinweis zum Stemma QT Stecker für die Neulinge
    Druckhinweise für den 3D-Druck (welche Lage, Support etc.)

 

Auch ohne diese Hinweise konnte ich das Krabbeltier gut zum Laufen bringen.

 




Weiter zu [Elektronik, Platine und Teile](https://github.com/teuler/robotling2/wiki/Electronik,-Platine,-und-Teile)  