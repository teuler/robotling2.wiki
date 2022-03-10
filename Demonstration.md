One simple demo program each for [MMBasic](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MMBasic) and [MicroPython](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MicroPython) can be found in [Code](https://github.com/teuler/robotling2/tree/main/code). The basic functionality of the two programs is very similar, but there are minor differences. There are detailed explanations of the structure of the MMBasic program [here](https://github.com/teuler/robotling2/wiki/Kommentare-zum-MMBasic-Programm).

How to prepare the Pico, update the respective firmware if necessary and get the code onto the Pico is explained on separate pages for [MMBasic](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MMBasic) and [MicroPython](https://github.com/teuler/robotling2/wiki/Running-the-robot-with-MicroPython) respectively.

## Basic functionality

After starting the program, the robot waits for the 'A' key to be pressed. If the robot is active, the program is terminated by pressing the `X` key. When the robot is active, it will start running; the RGB LED on the display breakout will pulsate. As described in [Distance Sensors](https://github.com/teuler/robotling2/wiki/Sensoren#distanzsensoren), the robot will only run forward if no object is detected by the sensors and no table edge is detected. Depending on the obstacle, the robot stops and turns away from the obstacle or, if necessary, goes back a few steps first.

The display shows various values, including the battery level, what "type" of obstacle was detected, and the readings from the sensors. This display currently differs between the MicroPython and the MMBasic version.

## Calibration of the leg position

Coming soon.

Continue to [Extensions & Modifications](https://github.com/teuler/robotling2/wiki/Erweiterungen-&-Modifikationen)  
