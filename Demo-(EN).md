One simple demo program each for [MMBasic](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MMBasic) and [MicroPython](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MicroPython) can be found in [Code](https://github.com/teuler/robotling2/tree/main/code). The basic functionality of the two programs is very similar, but there are minor differences. There are detailed explanations of the structure of the MMBasic program [here](https://github.com/teuler/robotling2/wiki/Kommentare-zum-MMBasic-Programm).

How to prepare the Pico, update the respective firmware if necessary and get the code onto the Pico is explained on separate pages for [MMBasic](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MMBasic) and [MicroPython](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MicroPython) respectively.

## Basic functionality

After starting the program, the robot waits for the 'A' key to be pressed. If the robot is active, the program is terminated by pressing the `X` key. When the robot is active, it will start running; the RGB LED on the display breakout will pulsate. As described in [Distance Sensors](https://github.com/teuler/robotling2/wiki/Sensoren#distanzsensoren), the robot will only run forward if no object is detected by the sensors and no table edge is detected. Depending on the obstacle, the robot stops and turns away from the obstacle or, if necessary, goes back a few steps first.

The display shows various values, including the battery level, what "type" of obstacle was detected, and the readings from the sensors. This display currently differs between the MicroPython and the MMBasic version.

## Calibration of the leg position

A short [MicroPython script](https://github.com/teuler/robotling2/blob/main/code/micropython/calibrate_servos.py) helps to calibrate the leg and servo positions. One loads it into the editor of choice and executes it in the REPL directly on the microcontroller. It queries all servos and their extreme positions one after the other; one can then confirm the current position in each case (`y`) or correct it by entering a positive or negative amount in microseconds.

At the beginning of the script it expects the following information:
```
SRV_ID = bytearray([0,1,2])
SRV_PIN = bytearray([board.D21, board.D10, board.D2])
SRV_RANGE_US = [(1110, 1810), (1100, 1800), (1291, 1565)]
SRV_RANGE_DEG = [(-40, 40), (-40, 40), (-20, 20)]
```
When the script has run, it prints the lines `SRV_RANGE_US` and `SRV_RANGE_DEG` to the history, which can be used to replace the corresponding lines in [`rbl2_config.py`](https://github.com/teuler/robotling2/blob/main/code/micropython/rbl2_config.py).

Continue to [Extensions & Modifications](https://github.com/teuler/robotling2/wiki/Erweiterungen-&-Modifikationen)  
