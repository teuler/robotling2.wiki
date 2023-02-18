## Design

Because of the [simple mechanics](https://github.com/teuler/robotling2/wiki/Mechanik), except for the 3D-printed parts, the design requires only the servos, ball bearings (where plastic parts move against each other), a battery, and a simple circuit board with pico-controller (__Fig. 2.1__). The standard version also includes a small OLED display showing the state of the robot, and three front-mounted distance sensors. 

A complete list of parts can be found [here](https://github.com/teuler/robotling2/wiki/Elektronik,-Platine,-und-Teile#Electronics_Parts); alternatives are listed under [modification](https://github.com/teuler/robotling2/wiki/Erweiterungen-&-Modifikationen) and [sensors](https://github.com/teuler/robotling2/wiki/Sensoren). 


Fig. 2.1 - Overview |
:--|
[<img src="https://github.com/teuler/robotling2/blob/main/pictures/Abb_Mechanik_2.png" alt="Drawing" width="880"/>](https://github.com/teuler/robotling2/blob/main/pictures/Abb_Mechanik_2.png) |

## Assembly instructions

### 3D printing
All `.stl` files are (now) oriented as they should be printed. The following parts need support: `rear_bottom.stl`, `rear_bottom_lipo1000.stl`, `board_carrier.stl`, `sensor_adapter_tof_pololu.stl` and `front_bottom.stl`.

I used a [Dremel 3D45](https://www.dremel.com/de/de/p/dremel-digilab-3d45-3d-drucker-3d45-01-v724) (default settings "Medium Quality - 0.2 mm; gradual infill") and ECO-ABS as printing filament. PLA usually works as well; however, my impression is that the parts are more brittle and you have to be more careful when bending parts up a bit to assemble them.

### Screws
In all places where you can put a screw through, M3 through-bolts (i.e. machine screws with nuts) - except when mounting the board, where you need M2 through-bolts. Where something is screwed into a plastic block (e.g. the servos), you need small pull-through screws; here I use the screws that usually come with servos. For the "hinge" on the sensor arm, I also use small pull-in screws.

### Bearing of the legs
Deep groove ball bearings ([6 x 3 x 2.5 mm MR63ZZ](https://www.amazon.de/gp/product/B07BG96MH9/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)) must be used at the front bottom (left and right) and at the rear top and bottom (left and right) so that the legs fit well and move easily.

### Mounting the servo horns
The servo horns should be fitted so that they sit as close to the center of the servo range as possible when the respective pair of legs is in the neutral position. 

### Length of connecting rod
The front and rear legs of one side are connected at the bottom with a [rod](https://github.com/teuler/robotling2/blob/main/printed_parts/bar_medium.stl) to move them together with a servo. There are three different length rods; depending on the rod length, the basic position of the legs is slightly different (more perpendicular to the sides or angled slightly forward and back). Which bar you choose is a matter of taste; however, the longer the bar, the more the range of motion of the legs is restricted. Deep groove ball bearings should also be used here.

### Feet
To make the feet slip less, you can put a short piece of shrink tubing over them (tip from *Carsten Wartmann*) or alternatively use "rubber shoes" (e.g. [these](https://www.amazon.de/gp/product/B07VC4MV21/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&th=1); tip from _Carsten Otto_).

### Voltage regulator module
[<img align="left" src="https://github.com/teuler/robotling/blob/master/pictures/warnung.png" alt="Drawing" width="32"/>](https://github.com/teuler/robotling/blob/master/pictures/warnung.png)
**WARNING**: _The socket `J2` was designed for the 5V step-up voltage converter module Pololu U1V10F5. However, this module is no longer available. An almost equivalent replacement is the module [U3V16F5](https://shop.pimoroni.com/products/step-up-voltage-regulator-1?variant=40494325203027). But there the pins for `VIn` and `VOut` are swapped, i.e. the replacement module must be plugged in "head down" (=components towards the board)!!_

### Wiring
Lead the cable of the middle servo down through the hole in the base plate on the right side (seen from behind). Now you can thread all three servo cables from below through the central hole in the base plate to the top; when you have soldered the connections for the servos to the bottom of the board, almost all the wiring is inside. The cable from the battery, however, I lead around the outside, because you have to be able to change the battery easily. Depending on the length of the cables, you have to shorten them a bit.

Continue to [Electronics, board and parts](https://github.com/teuler/robotling2/wiki/Elektronik,-Platine,-und-Teile)  