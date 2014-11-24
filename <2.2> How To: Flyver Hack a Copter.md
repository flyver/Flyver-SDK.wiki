# How to:
## Hack a common copter and make it Flyver ready
**Tricopter, quadcopter, hexacopter, octacopter with IOIO OTG board**

_Flyver currently works only with quads!_

The radio controlled copters have a common base. We decided to benefit from that and create an easily hackable solution for building a software independent layer with SDK - [Flyver SDK](http://flyver.co). 

This is a walkthrough to get you started with hacking your copter and start using Flyver with it. 

**All ready to fly copters have:**
* Frame
* Brushless DC motors
* Electronic speed controllers (ESCs)
* Power supply board
* Radio Control (Transmitter and receiver)
* Control Board, sensors and GPS
* Lipo Battery

From this standard setup we should remove the components we don't need. Those are the Radio Control and the control board along with the motion sensors and GPS. We will replace them with an Android smartphone and IOIO OTG board. 


**Flyver copter base:**
* Frame
* Brushless DC motors
* Electronic speed controllers (ESCs)
* Power supply board
* Lipo Battery
* IOIO OTG Board
* Smartphone

**IOIO OTG board:**
* Documentation:
  * https://github.com/ytai/ioio/wiki
* Sold in:
  *  https://www.sparkfun.com/
  *  http://www.aliexpress.com/

**Android Smartphone:**
* Android 4.2+
* Acceleromenter, Gyroscope, Compass
* Barometer
* GPS

## Start hacking:
Full connection schematics:

![Schematics](https://github.com/flyver/Flyver-SDK/blob/master/hardware/connections.jpg)

1.**Open your copter and expose the motors and the motor drivers (ESCs)**

* Remove all the components we don't need (if they are available):
  - Original control board
  - Radio receiver board
  - GPS
  - Compass 
  - Antennas and other unused leads 

**Info:**
`The motor drivers aka electronic speed controllers (ESCs) are used to provide enough current and the right signal to spin the brushless motors.They usually have 3 different set of cables: (1) Black and red thick cables used to connect to a battery or the power supply board. (2) Three same colored thick cables (sometimes colored) connected to the brushless motor. (3) Set of three colored (white or yellow, red and black) thin cables used to connect them to the radio receiver or the controller board.Very often the red cable is removed and you are left with black and white (or yellow) cables. We will use the black and white cables to connect to the IOIO OTG board.`

**Note!** _Color code of the cables might be different but this is the idea. If colors are different, you are on your own to figure out which are which (easy)._

2.**Connect ESCs to the IOIO**
 * Take all the black leads from all of the ESCs and connect them to GND pins on the IOIO board.
 * Take all white leads and connected them to the appropriate pins on the IOIO. 
 For quadcopter those are:
    * Front clockwise spinning motor - pin 34
    * Front anticlockwise spinning motor - pin 35
    * Rear clockwise spinning motor - pin 36
    * Read anticlockwise spinning motor - pin 37


_If you don't know their direction, you could put them on the right pin after you are able to spin them with Flyver and check their direction. Alternatively, this could be done through the setting in the software._

3.**Connect the battery signal**
 * Connect the battery signal pin from the power supply PCB to the IOIO (Pin 46)

_Some copters have a 3 piece wire from the power supply board. It has black, red and yellow(or other) color leads. The yellow one is the battery signal cable. The red one is a 5 volts you could use to power the IOIO - step 4_

_NB! On some models the battery voltage pin is  made for 5V ADC. IOIO OTG supports maximum of 3.3V and you could easily damage the board. Before using it, make sure that the voltage reading does not exceed 3.3 volts. If it does, it will be better to add the two resistors into a voltage divider circuit._
_NB! If you don't have the 3 colored cable coming from the power supply board you will have to make a voltage divider with two resistors and obtain this signal from the battery yourself. Guide for doing this will be available soon. Alternatively, you could skip this step and drive your copter without knowing it's battery status._

4.**Power the IOIO**
 * Connect a 5 - 15 volts to the Vin pin of the IOIO Board

_The 5-15 volts are available at variety of places in your copter. On some models you could take it from the red lead of the 3 leads cable coming out of the power supply board. Alternatively, the thin 3 cables coming out of the ESC also have the red lead with 5 volts to give your IOIO the power it needs (make sure that the ESC actually output 5 V). If those are not available too, just solder two leads (red, black) straight from points where the battery connects to the power supply board. A battery with up to 3 cells (11.1 volts) is fine for power supplying the IOIO_

5.**Organize your cables and close back the frame**
 * Connect a 5 volts lead to the Vin pin of the IOIO Board

6.**Start your Hello Flyver App*

7.**Start your Flyver RC App**
* This is the remote control of your copter.

8.**Plug the battery in**

9.**Start playing with your SmartDrone**