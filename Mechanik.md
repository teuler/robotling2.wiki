## Fortbewegung

Der Roboter benutzt ein sehr einfaches Prinzip zur Fortbewegung, das vom 20 Jahre alten Buch [„Insectronics“ von Karl Williams](https://www.amazon.de/Insectronics-Build-Walking-Electronics-Robotics/dp/0071412417) inspiriert ist. Der erste Servo bewegt das rechte Vorder- und Hinterbein vor oder zurück; der zweite Servo tut dies auf der linken Seite (__Abb. 1.1__). Der dritte Servo bewegt die mittleren Beine auf und ab. 

Abb. 1.1 - Mechanik |
:--|
[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Abb_Mechanik_1.png" alt="Drawing" width="880"/>](https://github.com/teuler/robotling2/blob/main/pictures/Abb_Mechanik_1.png)

Um vorwärtszulaufen, kippt der dritte Servo den Roboter zunächst auf eine Seite, sodass nur das Vorder- und Hinterbein der anderen Seite den Boden berühren. Schwingen diese Beine nun nach hinten, bewegt sich der Roboter schräg nach vorne. Gleichzeitig drehen sich die in der Luft hängenden Vorder- und Hinterbeine nach vorne. Dann kippt der Roboter auf die andere Seite, und die nun auf dem Boden stehenden Beine bewegen sich zurück – es entsteht eine etwas watschelnde Vorwärtsbewegung. 

Um auf der Stelle zu drehen, muss man diese Sequenz nur leicht abändern; zum rückwärts krabbeln, kehrt man die Bewegungsrichtung der Beine einfach um. 

---
Weiter zu [Aufbau und Hinweise zum Zusammenbau](https://github.com/teuler/robotling2/wiki/Aufbau-und-Hinweise-zum-Zusammenbau)  