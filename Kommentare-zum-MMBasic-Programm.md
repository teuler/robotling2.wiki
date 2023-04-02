- [Das Hauptprogramm](https://github.com/teuler/robotling2/wiki/Kommentare-zum-MMBasic-Programm#-das-hauptprogramm)
- [Die Roboter-API](https://github.com/teuler/robotling2/wiki/Kommentare-zum-MMBasic-Programm#-die-roboter-api-nun-in-rbl_libbas)
- [Hinweise zur Servo-Pin-Belegung](https://github.com/teuler/robotling2/wiki/Kommentare-zum-MMBasic-Programm#hinweise-zu-servo-pin-belegung)


### <a name="Programm"></a> Das Hauptprogramm

In diesem Abschnitt wird das Hauptprogramm ausschnittweise erklärt. Das komplette Programm findet man [hier](https://github.com/teuler/robotling2/blob/main/code/mmbasic/robasling_v1_01.bas).

[<img align="left" src="https://github.com/teuler/robotling/blob/master/pictures/warnung.png" alt="Drawing" width="32"/>](https://github.com/teuler/robotling/blob/master/pictures/warnung.png) **Hinweis**: __Hier wird eine ältere Version des Programms (v1.01) beschrieben, aber grundsätzlich sind Funktionen und Aufbau bei den aktuellen Programmversionen (v1.1x) sehr ähnlich.__

#### 1. Definitionen

Nach den Versionsinformationen folgen Angaben über die Optionen, die gesetzt sein sollten, damit das Programm Geräte (wie z.B. das Display) an den erwarteten Pins findet.
```
[...]
' Assumed options:
'   OPTION COLOURCODE ON
'   OPTION DISPLAY 64, 80
'   OPTION CPUSPEED 133000
' With PicoDisplay:
'   OPTION SYSTEM SPI GP18,GP19,GP20
'   OPTION LCDPANEL ST7789_135, RLANDSCAPE, GP16,GP22,GP17
'   OPTION GUI CONTROLS 10
```
Arrays beginnen mit dem Index `0` und alle Variablen müssen explizit deklariert werden.
```
Option Base 0
Option Explicit
```
[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Robotling2_board_v1_a_tn.jpg" alt="Drawing" align="right" width="400"/>](https://github.com/teuler/robotling2/blob/main/pictures/Robotling2_board_v1_a_tn.jpg)

Es folgt die Definition, wie auf welchen Pin vom Sensorport vorne am Roboter zugegriffen werden kann ...
```
Const R.TX        = 6  ' COM2
Const R.RX        = 7  '
Const R.SDA       = 1  ' I2C
Const R.SCL       = 2
Const R.A0        = 31 ' ADC0
Const R.A1        = 32 ' ADC1
Const R.A2        = 34 ' ADC2
Const R.D0        = 5
```
... und ein paar Konstanten, die das Verhalten des Programms generell regeln.
```
Const R.SERVOS_ON = 1  ' 0=Servos stay off (for testing purposes)
Const R.DISPLAY   = 1  ' 0=PicoDisplay not used
Const R.VERBOSE   = 0  ' 0=No logging to the console
```

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/tof_sensors.png" alt="Drawing" align="right" width="240"/>](https://github.com/teuler/robotling2/blob/main/pictures/tof_sensors.png)

Der Roboter besitzt drei vorne montierte [Abstandssensoren](https://www.pololu.com/product/4064), die Distanzen bis 50 cm erfassen und als gepulstes Signal zurückliefern.

Sie sind schräg nach unten ausgerichtet und messen den Abstand zum Boden. Durch diese Anordnung können nicht nur Hindernisse erkannt werden, sondern auch Tischkanten. Hier werden die relevanten Abstände definiert: Alles was im Bereich 5-20 cm gemessen wird, ist "freie Fläche", kleinere Abstände werden als Hindernisse interpretiert, größere als Kanten.
```
Const R.D_CLIFF   = 20 ' Distance threshold (cm) for cliff
Const R.D_OBJECT  = 5  ' Distance threshold (cm) for obstacle
Const R.D_MAX     = 30 ' Max. displayed distance (cm)
```

#### 2. Initialisierung

Da es in dieser Implementierung von MMBasic keine Funktionsbibliotheken in getrennten Dateien gibt, muss der gesammte Code in eine Programmdatei. Um nicht immer durch jede Menge Code scrollen zu müssen, um ans Hauptprogramm zu kommen, sind alle Funktionen des Roboters inklusive der Initialisierung weiter hinten. Um in den Initialisierungsbereich zu kommen, wird hier ein verpöntes `GoTo`verwendet; die Initialisierungsroutine springt anschließend nach `RobotMain`, und das Hauptprogramm kann beginnen.

```
' Initialize hardware
GoTo InitRobot

' Start of main program
RobotMain:
  Dim integer n, running = 0, ev = 0
```

#### 3. Sensoren verbinden und Anzeige starten

Nun werden die drei oben genannten Distanzsensoren initialisiert und mit den Pins am Sensorport verbunden. Anschließend wird ein Splash-Screen gezeigt, die GUI des TFT-Display initialisiert und das Pulsieren der RGB-LED gestartet. Diese zeigt über die Farbe an, in welchem Zustand sich der Roboter gerade befindet - grün freier Weg und vorwärts laufen, gelb Hinderniss entdeckt, rot Abgrund detektiert.
```
  ' Initialize sensors
  R.CreateSensor 0, R.TX, POLOLU_TOF_50, 3, USE_PULSIN
  R.CreateSensor 1, R.RX, POLOLU_TOF_50, 3, USE_PULSIN
  R.CreateSensor 2, R.D0, POLOLU_TOF_50, 3, USE_PULSIN

  ' Create GUI controls (if display is enabled)
  R.Splash 2000
  R.CreateGUI

  ' Start heartbeat
  R.SetRGBLED C_READY, START_BEAT
```
#### 4. Tasten für Programmstart und -abbruch festlegen

Der folgende Code verbindet zwei der Tasten auf dem TFT-Display-Breakout mit Interrupt-Routinen, die das Programm starten (`A`) oder beenden (`X`).
```
  ' Set key A to start and key X to stop robot
  Dim integer abort_requested = 0
  Sub StartProg
    running = 1
  End Sub
  Sub AbortProg
    R.Log INFO, "User pressed key A"
    abort_requested = 1
  End Sub
  R.OnKey R.KEY_A, "StartProg"
  R.OnKey R.KEY_X, "AbortProg"
```
#### 5. Mögliche Ereignisse definieren

Hier werden Ereignisse definiert, die der Roboter mit seinen Sensoren erkennen kann. Die Bitmuster stellen da, wo im "Sichtfeld" ein Hindernis bzw. eine Kante erscheint.
```
  ' Possible events
  Const EV_NONE   = 0
  Const EV_OBJ_R  = &B000001
  Const EV_OBJ_C  = &B000010
  Const EV_OBJ_L  = &B000100
  Const EV_OBJ    = &B000111
  Const EV_CLF_R  = &B001000
  Const EV_CLF_C  = &B010000
  Const EV_CLF_L  = &B100000
  Const EV_CLF    = &B111000
```

#### 6. Hauptschleife

Nun wird darauf gewartet, dass der Benutzer `A` drückt und den Roboter loslaufen lässt.
```
  ' Wait for key A to start program
  Do While Not(running): R.Spin 100: Loop
```

Die Hauptschleife:

   1. `R.Spin 100` (anstatt `Pause 100`) wartet für 100 ms und sorgt dafür, dass Sensoren ausgelesen werden und die LED weiter pulsiert.
   2. Die Werte der Distanzsensoren werden in `ev` als Bitmuster kodiert.
   3. Je nach Ereignis (`ev`) dreht sich der Roboter vom Hindernis oder der Kante weg; wenn nichts detektiert wird, läuft der Roboter gerade aus.
   4. Am Ende der Schleife wird überprüft, ob der Benutzer die `X` Taste auf dem Display-Breakout gedrückt hat.

```
  ' Start moving
  Do While running
    R.Spin 100

    ' Check for object and/or cliff
    ev = 0
    ev = ev Or Choice(R.Sensor(2) < R.D_OBJECT, EV_OBJ_R, 0)
    ev = ev Or Choice(R.Sensor(2) > R.D_CLIFF, EV_CLF_R, 0)
    ev = ev Or Choice(R.Sensor(1) < R.D_OBJECT, EV_OBJ_C, 0)
    ev = ev Or Choice(R.Sensor(1) > R.D_CLIFF, EV_CLF_C, 0)
    ev = ev Or Choice(R.Sensor(0) < R.D_OBJECT, EV_OBJ_L, 0)
    ev = ev Or Choice(R.Sensor(0) > R.D_CLIFF, EV_CLF_L, 0)

    ' Respond to event
    If ev = 0 Then
      ' Nothing detected, just walk ahead
      R.SetRGBLED C_READY
      R.Move FORWARD, 200
    ElseIf ev And EV_CLF Then
      ' Some cliff detected
      R.SetRGBLED C_DETECT_CLIFF
      R.Move BACKWARD, 100
      R.Spin 2000
      R.Move Choice(Rnd() > 0.5, TURN_LEFT, TURN_RIGHT), 100
      R.Spin 2000
    ElseIf ev And EV_OBJ Then
      ' Some object detected
      R.SetRGBLED C_DETECT_OBJ
      If ev And EV_OBJ_R Then
        R.Move TURN_LEFT, 150
        R.Spin 2000
      ElseIf ev And EV_OBJ_L Then
        R.Move TURN_RIGHT, 150
        R.Spin 2000
      EndIf
    EndIf

    ' Check if still running
    running = Not(abort_requested)
  Loop
```
Wenn die Hauptschleife verlassen wurde, hält der Roboter an und schaltet ab. Das Programm endet.
```
  ' Shutting down
  R.Stop
  R.Spin 2000, END_OF_MOVE
  R.Shutdown
  Print "Done"
End
```

### <a name="API"></a> Die Roboter-API (nun in `rbl_lib.bas`)

#### _Pinbelegung_

Die Robotling2-Funktionsbibliothek (library) erwartet die folgende Pin-Belegung:
```
'   M1  = Pin 14 (GP10) -> Servo motor 1 (PWM5A)
'   M2  = Pin 27 (GP21) -> Servo motor 2 (PWM2B)
'   M3  = Pin 4  (GP2)  -> Servo motor 3 (PWM1A)
'   LED = Pin 15 (GP11) -> Onboard LED
```

Falls ein Time-Of_Flight Distanzsensor von Pololu angeschlossen ist:
```
'   A0  = Pin 32 (GP26) -> left distance sensor out
'   A1  = Pin 32 (GP27) -> centre distance sensor out
'   D0  = Pin 5  (GP3)  -> right distance sensor out
```

#### Wichtige Konstanten

Die Belegung der Erweiterungsleiste (servo port):
```
Const R.TX  = 6   ' GP4  / COM2
Const R.RX  = 7   ' GP5
Const R.SDA = 1   ' GP0  / I2C
Const R.SCL = 2   ' GP1
Const R.A0  = 31  ' GP26 / ADC0
Const R.A1  = 32  ' GP27 / ADC1
Const R.A2  = 34  ' GP28 / ADC2
Const R.D0  = 5   ' GP3
Const R.D1  = 29  ' GP22
```
- ```R.DISPLAY```
  Gibt die Art des erkannten Displays an (siehe `R.GetDisplayType()`)

#### Globale Variablen

- ```R.LibVersion```  
  liefert die Version der Bibliothek als Gleitkommazahl
- ```R.Name$```  
  liefert derzeit `Robotling2`

- ```R.Servos_On```  
  1=Default, Servos sind an; 0=Servos bleiben aus
- ```R.Verbose```  
  1=Default, es werden Zustandsnachrichten ausgegeben; 0=Keine Nachrichten
- ```R.Debug```  
  0=Default, 1=Detailierte Fehlermeldung werden ausgegeben

- ```R.D_Cliff``` in cm  
  20=Default, alles jenseits dieses Abstands ist eine Klippe   
- ```R.D_Object``` in cm  
  5=Default, alles näher als dieser Abstand ist ein Hindernis

#### Subroutinen und Funktionen

#### Bewegung

- ```R.Move mode, vel```  
  Lässt den Roboter abhängig von `mode`zu loslaufen.
  `mode` kann die Werte `STOP`, `FORWARD`, `TURN_LEFT`, `TURN_RIGHT` oder `BACKWARD` annehmen.
  `vel` gibt die Geschwindigkeit in Prozent an.

- ```R.Stop```  
  Hält den Roboter an.

- ```R.isMoving() As integer```  
  Liefert 1 zurück, wenn eine Bewegung im Gange ist, ansonsten 0.

- ```R.MoveServos dt_ms, a1_deg, a2_deg, a3_deg```  
  Bewegt die Servomotoren innerhalb von `dt_ms` Millisekunden zu den Winkeln `a1_deg`, `a2_deg` und `a3_deg`.
  Der Befehl stößt die Bewegung an und kehrt sofort zurück; die Bewegung selbst wird von einer Interrupt-Routine am laufen gehalten.

- ```_Angle2Duty(i, a_deg) As float```   
  Berechnet für Servomotor `i` anhand eines Winkels (in °) den "duty cycle" (in %).

#### Power

- ```R.Shutdown```  
  Fährt den Roboter herunter

- ```R.Power state```  
  Schaltet die Servos und ggf. ein Display an (1) oder aus (0)

#### LEDs

- ```R.SetLED state```  
  Schaltet die LED auf dem Robotling2-Board an (1) oder aus (0).

- ```R.SetRGBLED rgb, mode```  
  Setzt die RGB-LED auf dem Breakout des PicoDisplays auf die Farbe `rgb`.
  `mode` kann weggelassen werden (=nur Farbe setzen), `START_BEAT` (Pulsieren starten) oder `STOP_BEAT` (Pulsieren anhalten) sein.

#### Sensoren  

- ```R.CreateSensor i, pin, type, nAv, mode```  
  Initialisiert den Sensor `i` des Typs `type` am Pin `pin`.
  `type` kann `SHARP_IR_15` oder `POLOLU_TOF_50` sein
  `nAv` ist die Anzahl der Messungen, die gemittelt werden ("sliding average")
  `mode` kann beim Typ `POLOLU_TOF_50` den Wert `USE_PULSIN` (=benutze `Pulsin`) annehmen.

- ```R.Dist_cm(i)```   
  Liefert die gemessene Distanz (in cm) für Sensor `i` zurück.

#### Display

- ```R.GetDisplayType()```
  Versucht das angeschlossene Display zu erkennen:  
  0= kein Display erkannt  
  1= Pimoroni 240x135 pico display pack (1)  
  2= Pimoroni 240x240 1.3" display   

- ```R.Splash t_ms```  
  Zeigt den Splash-Screen mit Versionsinformationen für `t_ms` Millisekunden an.

- ```R.CreateGUI```  
  Erzeugt eine GUI auf dem Display, falls eines angeschlossen ist.

- ```R.UpdateGUI t_on_s```  
  Aktualisiert die GUI auf dem Display.
  Wenn `t_on_s` > 0 wird die GUI auch aktualisiert, wenn sich der Roboter sich im
  Ruhezustand befindet.

- ```R.OnKey key, cb$```  
  Hängt die Routine mit dem Namen `cb$` an den Schalter `key` auf dem Display-Breakout.
  `key` kann `R.KEY_A`, `R.KEY_B`, `R.KEY_X` oder `R.KEY_Y` sein.  
  **Nur für `R.DISPLAY = 1`**

#### Status und Kontrolle

- ```R.Spin tout_ms, untilMoveDone```  
  Wartet für `tout_ms` Millisekunden; wenn `untilMoveDone = END_OF_MOVE`
  kehrt die Funktion bereits zurück, wenn die laufende Bewegung abgeschlossen ist.  
  **Diese Routine muss statt `Pause` aufgerufen werden, da `R.Spin` verschiedene Prozesse am Laufen hält, wie z.B. das Auslesen der Sensoren, das Pulsieren der RGB-LED und das Updaten der GUI auf dem Display.**

- ```R.Log type, msg$```  
  Gibt die Nachricht `msg$` vom Typ `type` (`NONE`, `INFO` oder `ERR`) im Terminal aus.

- ```R.Mode()```  
  Liefert den aktuellen Status (`mode`) des Roboters zurück.  
  `R.State$(R.Mode())` liefert den Status als String.


### Hinweise zu Servo-Pin-Belegung

Die Pins der Servomotoren werden entsprechend der Belegung auf der Platine im Programm über Konstanten festgelegt:
```
  Const R.M1  = 14 ' Servo motor 1 (PWM5A)
  Const R.M2  = 27 ' Servo motor 2 (PWM2B)
  Const R.M3  = 4  ' Servo motor 3 (PWM1A)
```
Man sollte daher meinen, dass man einfach die Pins ändern, um die Servos über andere Pins zu betreiben. Leider macht dies MMBasic nicht einfach, denn obwohl die Zuordnung von Pin und PWM-Kanal (z.B. Pin 14 -> PWM5A) eigentlich beim Pico festgelegt ist - jeder Pin kann nur einen bestimmten Kanal steuern - verlangt SetPin explizit die Kanalnummer (z.B. `SetPin 14, PWM5A`). Als Kanalnummer wird hier keine Variable akzeptiert. Bei der Ansteuerung des PWM-Kanals durch `PWM` (z.B. PWM 5, SERV_FREQ_HZ, p0) kann der Kanal zwar eine Variable sein, aber der Befehl steuert ein PWM-Kanalpaar, d.h. die Angabe `PWM5A` landet als Kanalpaarnummer (5) und Argumentposition (=Kanal A oder B) in der Parameterliste. D.h. man kann aus der Pin-Nummer zwar auf den Kanal schließen, aber der Code, der ein flexibles Wechseln der Pins ermöglicht, ist umständlich.

Der Einfachheit halber stehen daher am Ende des Programms (bzw. in der `library`-Version am Ende von `rbl_lib.bas`) zwei Subroutinen, die immer benutzt werden, wenn die Servos bewegt werden sollen. Möchte man also die Servo-Pins anpassen, muss man nur hier den Code ändern, damit die richtigen PWM-Kanäle angesteuert werden:
```
Sub _SetPin_M123
  SetPin R.M1, PWM5A
  SetPin R.M2, PWM2B
  SetPin R.M3, PWM1A
End Sub

Sub _PWM_M123 p0, p1, p2, off
  ' Set PWM for all walk servos or switch off (`off` == 1)
  If off Then
    PWM 5, OFF
    PWM 2, OFF
    PWM 1, OFF
  Else
    PWM 5, SERV_FREQ_HZ, p0
    PWM 2, SERV_FREQ_HZ,,p1
    PWM 1, SERV_FREQ_HZ, p2
  EndIf
End Sub
```
