- [Das Hauptprogramm](#Programm)
- [Die Roboter-API](#API)

### <a name="Programm"></a> Das Hauptprogramm

In diesem Abschnitt wird das Hauptprogramm ausschnittweise erklärt. Das komplette Programm findet man [hier](https://github.com/teuler/robotling2/blob/main/code/mmbasic/robasling_v1_01.bas)..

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

[<img src="https://github.com/teuler/robotling2/blob/main/pictures/tof_sensors.png" alt="Drawing" align="right" width="320"/>](https://github.com/teuler/robotling2/blob/main/pictures/tof_sensors.png)

Der Roboter besitzt drei vorne montierte Abstandssensoren, die schräg nach unten ausgerichtet sind und den Abstand zum Boden messen. Durch diese Anordnung können nicht nur Hindernisse erkannt werden, sondern auch Tischkanten. Hier werden die relevanten Abstände definiert: Alles was im Bereich 5-20 cm gemessen wird, ist "freie Fläche", kleinere Abstände werden als Hindernisse interpretiert, größere als Kanten.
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

### <a name="API"></a> Die Roboter-API

- ```R.Move mode, vel```  
  Lässt den Roboter abhängig von `mode`zu loslaufen.  
     - `mode` kann die Werte `STOP`, `FORWARD`, `TURN_LEFT`, `TURN_RIGHT` oder `BACKWARD` annehmen.  
     - `vel` gibt die Geschwindigkeit in Prozent an.

- ```R.Stop```  
  Hält den Roboter an.


- ```R.Shutdown```  
  Fährt den Roboter herunter


- ```R.Mode()```  
  Liefert den aktuellen Status (`mode`) des Roboters zurück.

- ```R.CreateSensor i, pin, type, nAv, mode```  
  Initialisiert den Sensor `i` des Typs `type` am Pin `pin`.
     - `type` kann `SHARP_IR_15` oder `POLOLU_TOF_50` sein
     - `nAv` ist die Anzahl der Messungen, die gemittelt werden ("sliding average")
     - `mode` kann beim Typ `POLOLU_TOF_50` 0 (verwende Interrupts) oder 1 (benutze `Pulsin`) sein

- ```R.Dist_cm(i)```  
  Liefert die gemessene Distanz (in cm) für Sensor `i` zurück.

- ```R.SetLED state```  
  Schaltet die LED auf dem Robotling2-Board an (1) oder aus (0).

- ```R.SetRGBLED rgb, mode```  
  Setzt die RGB-LED auf dem Breakout des PicoDisplays auf die Farbe `rgb`.
     - `mode` kann 0 (nur Farbe setzen), 1 (Pulsieren starten) oder 2 (Pulsieren anhalten) sein.

- ```R.Splash t_ms```  
  Zeigt den Splash-Screen mit Versionsinformationen für `t_ms` Millisekunden an.

- ```R.CreateGUI```  
  Erzeuge GUI auf dem Display.

- ```R.UpdateGUI```  
  Aktualisiere die GUI auf dem Display.

- ```R.OnKey key, cb$```  
  Hänge die Routine mit dem Namen `cb$` an den Schalter `key` auf dem Display-Breakout.
     - `key` kann `R.KEY_A`, `R.KEY_B`, `R.KEY_X` oder `R.KEY_Y` sein

- ```R.MoveServos dt_ms, a1_deg, a2_deg, a3_deg```  
  Bewege die Servomotoren innerhalb von `dt_ms` Millisekunden zu den Winkeln `a1_deg`, `a2_deg` und `a3_deg`. 
  Der Befehl stößt die Bewegung an und kehrt sofort zurück; die Bewegung selbst wird von einer Interrupt-Routine am laufen gehalten.

- ```R.isMoving() As integer```  
  Liefert 1 zurück, wenn eine Bewegung im Gange ist, ansonsten 0.

```
' - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
' Other commands
'
Sub R.Spin(tout_ms, untilMoveDone)
  ' Wait for maximally `tout_ms' or until condition
  Local integer i,j, t,t0, dt, n = Max(0, tout_ms) /SPIN_STEP_MS
  t0 = Timer
  If R.DISPLAY And _is_gui_ready Then R.UpdateGUI
  Do
    t = Timer
    _cb_updateRGBLED
    _cb_updateSensors
    _cb_gait
    If untilMoveDone = 1 And _serv_nSteps = 0 Then Exit Sub
    t = Timer -t
    If t > SPIN_STEP_MS Then
      Print "Spin too long"
    Else
      Pause Max(1, SPIN_STEP_MS -t)
    EndIf
    n = n -1
  Loop Until (n = 0) Or ((Timer -t0) > tout_ms)
End Sub

Sub R.Log(type, msg$)
  ' Log a message
  If Not(R.VERBOSE) Then Exit Sub
  Local integer i = Min(Max(0, type), Bound(R.MsgType$()))
  Print R.MsgType$(i),"|" +msg$
End Sub

```
  Const END_OF_MOVE    = 1
  Const START_BEAT     = 1
  Const STOP_BEAT      = 2
  Const USE_PULSIN     = 1

  Const C_READY        = RGB(8,64,0)
  Const C_OK           = RGB(96,255,0)
  Const C_WARN         = RGB(ORANGE)
  Const C_DETECT_CLIFF = RGB(RED)
  Const C_DETECT_OBJ   = RGB(ORANGE)
```



' --------------------------------------------------------------------------
' Internal methods
'
' ISRs to measure the length of pulses w/o having to wait for the result
' (other than with PULSIN)
Sub _cb_pulse0
  If Pin(_ISRPulse(0,0)) Then _ISRPulse(0,1) = Timer: Exit Sub
  _ISRPulse(0,2) = Timer -_ISRPulse(0,1)
End Sub

Sub _cb_pulse1[B
  If Pin(_ISRPulse(1,0)) Then _ISRPulse(1,1) = Timer: Exit Sub
  _ISRPulse(1,2) = Timer -_ISRPulse(1,1)
End Sub

Sub _cb_pulse2
  If Pin(_ISRPulse(2,0)) Then _ISRPulse(2,1) = Timer: Exit Sub
  _ISRPulse(2,2) = Timer -_ISRPulse(2,1)
End Sub

Sub _cb_updateSensors
  ' Update sensor data -> _sensors(i,2)
  Local integer j
  For j=0 To MAX_SENSORS-1
    If _sensors(j,0) <> NONE Then R.Sensor(j) = R.Dist_cm(j)
  Next j
End Sub

Sub _cb_updateRGBLED
  ' Keep LED pulsing
  Local integer r,g,b
  r = Int(100*(_rgbLED_col >> 16)/255)
  g = Int(100*((_rgbLED_col And &H00FF00) >> 8)/255)
  b = Int(100*(_rgbLED_col And &HFF)/255)
  If _rgbLED_n > 0 Then
    Local float f = Abs(_rgbLED_i)/_rgbLED_n
    r = Int(r*f)
    g = Int(g*f)
    b = Int(b*f)
    If Sgn(_rgbLED_i) < 0 Then
      _rgbLED_i = Choice(Abs(_rgbLED_i) > 0, _rgbLED_i+1, 1)
    Else
      _rgbLED_i = Choice(_rgbLED_i < _rgbLED_n, _rgbLED_i+1, -(_rgbLED_n-1))
    EndIf
  EndIf
  PWM 3, 1000, 100-r, 100-g
  PWM 4, 1000, 100-b,
End Sub

Sub _cb_moveServos
  ' Keeps the servos updated (Timer 1)
  If _serv_nSteps > 0 And R.SERVOS_ON Then
    Local integer i
    For i=0 To 2
      _serv_curPos(0,i) = _serv_curPos(0,i) +_serv_step(0,i)
      _serv_curPos(1,i) = _serv_curPos(1,i) +_serv_step(1,i)
      'Print _serv_curPos(1,i)
    Next i
    PWM 5, SERV_FREQ_HZ, _serv_curPos(1,0)
    PWM 2, SERV_FREQ_HZ,,_serv_curPos(1,1)
    PWM 1, SERV_FREQ_HZ, _serv_curPos(1,2)
    _serv_nSteps = _serv_nSteps -1
    If _serv_nSteps = 0 Then
      PWM 5, SERV_FREQ_HZ, _serv_trgPos(1,0)
      PWM 2, SERV_FREQ_HZ,,_serv_trgPos(1,1)
      PWM 1, SERV_FREQ_HZ, _serv_trgPos(1,2)
      For i=0 To 2
        _serv_curPos(0,i) = _serv_trgPos(0,i)
        _serv_curPos(1,i) = _serv_trgPos(1,i)
      Next i
    EndIf
  EndIf
End Sub

Sub _cb_gait
  ' Keeps gait updated and robot walking (Timer 2)
  Local integer i, a0,a1, v
  Local float vel = 1/Max(1, (_curVel/100))
  R.SetLED 1
  If _newState = RBOT_STOPPING Then
    ' Stop robot immediately
    i = GAIT_I_STOP
    R.MoveServos _gait(3,i), _gait(0,i), _gait(1,i), _gait(2,i)
    _gaitPtr = _gait(4,i)
    _state = RBOT_STOPPING
    _newState = RBOT_NONE
    R.Log NONE, "Stopping ..."
  Else
    If _serv_nSteps = 0 Then
      ' Servo move has ended
      If _state = RBOT_STOPPING Then
        ' Robot has stopped
        _state = RBOT_IDLE
        R.Log NONE, "Idle."
      Else
        If _newState = RBOT_NONE Then
          ' No new state requested
          If _gaitPtr >= 0 Then
            ' If gait ongoing, start next servo move
            i = _gaitPtr
            a0 = _gait(0,i) *_dir(0)
            a1 = _gait(1,i) *_dir(1)
            R.MoveServos _gait(3,i)*vel, a0, a1, _gait(2,i)
            _gaitPtr = _gait(4,i)
          EndIf
        ElseIf _newState <> RBOT_IDLE Then
          ' A new state was requested ...
          Math set 1, _dir()
          If _newState = RBOT_TURN_L Then
            i = GAIT_I_TURN
            _dir(0) = -1
          ElseIf _newState = RBOT_TURN_R Then
            i = GAIT_I_TURN
            _dir(1) = -1
          Else
            i = GAIT_I_WALK
            If _newState = RBOT_BACKING Then
              Math set -1, _dir()
            EndIf
          EndIf
          v = _gait(3,i)
          a0 = _gait(0,i) *_dir(0)
          a1 = _gait(1,i) *_dir(1)
          R.MoveServos v*vel, a0, a1, _gait(2,i)
          _gaitPtr = _gait(4,i)
          _state = _newState
          _newState = RBOT_NONE
          R.Log INFO, "New state ->" +R.State$(_state)
        EndIf
      Else
        R.Log ERR, "Should not happen"
      EndIf
    EndIf
  EndIf
  R.SetLED 0
  'Print "#", _state, _newState, i, _gaitPtr, _serv_nSteps
End Sub

Function _Angle2Duty(i, a_deg) As float
  ' Converts angle (deg) into duty cycle (%) for servo motor i
  Local float a, r, t
  a = Min(Max(a_deg, _serv_range_deg(0,i)), _serv_range_deg(1,i))
  r = (a -_serv_range_deg(0,i)) /Abs(_serv_da(i))
  t = _serv_range_us(0,i) +_serv_dt(i) *r
  _Angle2Duty = t /SERV_FREQ_HZ
End Function

' ---------------------------------------------------------------------------
```