Jeweils ein einfaches Demoprogramm für [MMBasic](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MMBasic) und [MicroPython](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MicroPython) befindet sich in [Code](https://github.com/teuler/robotling2/tree/main/code). Die Grundfunktionalität der beiden Programme ist sehr ähnlich, aber es gibt kleine Unterschiede. Zum Aufbau des MMBasic-Programms gibt es [hier](https://github.com/teuler/robotling2/wiki/Kommentare-zum-MMBasic-Programm) detaillierte Erläuterungen.

Wie man den Pico vorbereitet, ggf. die jeweilige Firmware aktualisiert und den Code auf den Pico bekommt, ist auf eigenen Seiten für [MMBasic](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MMBasic) bzw. [MicroPython](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MicroPython) erklärt.

## Grundfunktionalität

Nach dem Programmstart wartet der Roboter darauf, dass die `A`-Taste gedrückt wird. Ist der Roboter aktiv, beendet man das Programm, indem man die `X`-Taste drückt. Wenn der Roboter aktiv ist, läuft er los; dabei pulsiert die RGB-LED auf dem Display-Breakout. Wie unter [Distanzsensoren](https://github.com/teuler/robotling2/wiki/Sensoren#distanzsensoren) beschrieben, läuft der Roboter nur vorwärts, wenn von den Sensoren kein Objekt erfasst wird und keine Tischkante erkannt wird. Je nach Hindernis, stoppt der Roboter und dreht sich vom Hindernis weg oder geht ggf. vorher ein paar Schritte zurück.

Das Display zeigt verschiedene Werte an, darunter den Batteriestand, welcher "Typ" Hindernis erkannt wurde und die Messwerte der Sensoren. Diese Anzeige unterscheidet sich derzeit zwischen der MicroPython- und der MMBasic-Version.

## Kalibrierung der Beinstellung

In Kürze.

Weiter zu [Erweiterungen & Modifikationen](https://github.com/teuler/robotling2/wiki/Erweiterungen-&-Modifikationen)  
