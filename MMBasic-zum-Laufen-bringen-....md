## PicoMite MMBasic

[MMBasic](https://mmbasic.com/) ist eine Implementierung von Microsoft BASIC, die direkt auf einer Reihe von Mikrocontrollern läuft, einschließlich dem [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/) mit dem rp2040-Chip. Der MMBasic-Interpreter wurde von Geoff Graham entwickelt; die vollständige Geschichte und detaillierte Informationen über unterstützte Hardware finden Sie auf seiner [Website](https://geoffg.net/). Der ["PicoMite"](https://geoffg.net/picomite.html) ist ein Raspberry Pi Pico, auf dem eine von Geoff Graham und Peter Mather implementierte MMBasic-Version läuft.

MMBasic erlaubt den direkten Zugriff auf die Hardware des Mikrocontrollers, unterstützt viele Kommunikationsprotokolle, enthält Treiber für Displays und SD-Karten und ist erstaunlich schnell. MMBasic verfügt über einen eingebauten Editor mit Syntax-Highlighting, was bedeutet, dass man zum Programmieren nur ein Terminalprogramm wie [TeraTerm] (https://www.heise.de/download/product/tera-term-51776) benötigt. Die PicoMite-Firmware ist [Open Source](https://github.com/UKTailwind/PicoMite) und wird von einem aktiven [Forum](http://www.thebackshed.com/forum/Microcontrollers) unterstützt. Darüber hinaus ist ein ausgezeichnetes [Handbuch](https://geoffg.net/Downloads/picomite/PicoMite_User_Manual.pdf) verfügbar.

## Laden der PicoMite MMBasic-Firmware

Wie man die MMBasic-Firmware auf den Pico lädt, ist in der [Anleitung] (https://geoffg.net/Downloads/picomite/PicoMite_User_Manual.pdf) beschrieben. Deshalb hier nur ein paar Hinweise, die ich für nützlich hielt:

- Bevor man den PicoMite auf einen Mikrocontroller lädt, der eine andere Firmware enthält (z.B. MicroPython), kann es sinnvoll sein, den Controller zunächst zu "nuken", d.h. [den Flash komplett zurückzusetzen](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#resetting-flash-memory).
- Wenn die MMBasic-Firmware bereits installiert ist: Anstatt den BOOTSEL-Knopf zu benutzen, genügt die Eingabe von "update firmware", um das RPI-RP2-Laufwerk aufzurufen und eine neue Version der MMBasic-Firmware hochzuladen. 
  > **Zu beachten ist, dass dabei auch alle Dateien im Flash gelöscht werden! Vor dem Update muss man sich immer vergewissern, dass eine aktuelle Sicherungskopie des Codes vorhanden ist!**
- Wie man die PicoMite MMBasic-Firmware aus dem Repository von Peter Mather erstellt, wird der Vollständigkeit halber [hier](https://github.com/teuler/robotling2/wiki/Building-MicroPython) erklärt. Aber dafür gibt es im Moment keine Notwendigkeit, außer vielleicht Neugierde.

## Hochladen des Codes

Wie im [PicoMite Manual](https://geoffg.net/Downloads/picomite/PicoMite_User_Manual.pdf) beschrieben, empfehle ich [TeraTerm](https://www.heise.de/download/product/tera-term-51776), um mit MMBasic auf dem Pico zu arbeiten. Um eines der [Demoprogramme](https://github.com/teuler/robotling2/tree/main/code/mmbasic) auf den Pico zu übertragen, geben Sie `xmodem receive` in das Terminal ein, und übertragen Sie dann das Programm vom PC über das Menü von TeraTerm (File/Transfer/XMODEM/Send). Um Programme auf dem PC zu speichern, geben Sie `xmodem send` ein und verwenden File/Transfer/XMODEM/Receive.