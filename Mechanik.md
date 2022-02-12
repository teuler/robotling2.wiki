## Fortbewegung

Der Roboter benutzt ein sehr einfaches Prinzip zur Fortbewegung, das im 20 Jahre alten Buch [„Insectronics“ von Karl Williams](https://www.amazon.de/Insectronics-Build-Walking-Electronics-Robotics/dp/0071412417) beschrieben ist. Der erste Servo bewegt das rechte Vorder- und Hinterbein vor oder zurück; der zweite Servo tut dies auf der linken Seite. Der dritte Servo bewegt die mittleren Beine auf und ab. 

Um vorwärtszulaufen, ... 
1. kippt der dritte Servo den Roboter zunächst auf eine Seite, sodass nur das Vorder- und Hinterbein der anderen Seite den Boden berühren. 
2. Schwingen diese Beine nun nach hinten, bewegt sich der Roboter schräg nach vorne. Gleichzeitig drehen sich die in der Luft hängenden Vorder- und Hinterbeine nach vorne. 
3. Dann kippt der Roboter auf die andere Seite, und die nun auf dem Boden stehenden Beine bewegen sich zurück – es entsteht eine etwas watschelnde Vorwärtsbewegung. 

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Abb_Mechanik_1.png" alt="Drawing" width="720"/>](https://github.com/teuler/robotling2/blob/main/pictures/Abb_Mechanik_1.png)

Um auf der Stelle zu drehen, muss man diese Sequenz nur leicht abändern; zum rückwärts krabbeln, kehrt man die Bewegungsrichtung der Beine einfach um. 