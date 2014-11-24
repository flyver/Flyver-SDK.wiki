Flyver is an open-source software development kit for drones.  It is designed to provide high level, hardware independent layer for programming drones. With Flyver you could create _core applications*_, services and _RC Apps*_ for drones.    

### Flyver Alpha
Our first release and stable version is Flyver Alpha.     
**Flyver Alpha** contains the basic elements for getting your quadcopter in the air and controlling it via RC application. 
You could also use all the available hardware in a standard Android phone to enhance the quadcopter's capabilities and create meaningful applications. Check Flyver Alpha Applications Examples [Flyver Alpha Applications Examples](https://github.com/flyver/Flyver-SDK/wiki/-9--Examples-of-Flyver-Alpha-Apps).

### Flyver Beta
Flyver Beta /SmartDrone/ is a system based on Android and running on a smartphone. The smartphone is replacing the standard autopilot (controller) found in drones and therefore the SmartDrone is born. The reasoning behind Android as OS and the smartphone as a controller could be found in the [FAQ](https://github.com/flyver/Flyver-SDK/wiki/---FAQ).

Unlike some popular autopilots which market their remote control APIs as SDK, Flyver will give full freedom for the developer with the ability to create on-board applications, cloud services and remote control interfaces. 

### Github
Our Github contains two independent repos. 
* Flyver SDK contains all the libraries and modules used in Flyver. 
* Flyver Apps contains full applications made with Flyver SDK (_Core Apps_* and _RC Apps_*)

We would strongly recommend setting up and trying Flyver with the **Hello Flyver** and **Flyver RC** apps before building your applications from zero.

If you want to start flying with Flyver you will need the following hardware. 

_Note that you could still play around with Flyver SDK even without a drone, but rather run the application on your smartphone only._

### Hardware:
* Quadcopter ARF Kit*
  Options:
1. 1. 1. Buy our devkit with DJI Flywheel F330/F450 ARF from our partners at Basecamp - **Soon**
1. 1. 1. Hack drone you have already
1. 1. 1. Build it with another ARF kit
1. 1. 1. Build it from scratch.
* IOIO OTG Board - Connects the smartphone to the hardware
  Options:
  * Buy from [Sparkfun](https://www.sparkfun.com/products/11343)
  * Buy from [AliExpress](http://www.aliexpress.com/wholesale?catId=0&initiative_id=SB_20141113040125&SearchText=ioio+otg)
* Good Android Phone - Used as the brain of Flyver
  * Requirements [here](https://github.com/flyver/Flyver-SDK/wiki/-5--Requirements-for-SmartDrone-Core-Android-Phone)
* Any Android Phone - Used as a remote control for the drone**

**NB!**
* We support only quadcopters in X configuration at the moment, but variety of drones will be supported in the near future. 
* Remote control is provided by a second Android phone. However, Flyver will support variety of control interfaces as web, pc, smartphones, tablets, interactive devices. 

To build the applications you will also need the following software.

### Software:
* [Android Studio](https://developer.android.com/sdk/installing/studio.html)

## Procedure:
1. Assemble the quadcopter
2. Connect the IOIO OTG Board - Schematics here!
3. Install Hello Flyver application on the Android smartphone
4. Make sure your Android smartphone is NOT in debug mode.
5. Secure the smartphone to the copter horizontally and pointing in the forward direction of the copter. _The best way to secure the phone is with a plastic case for the specific model_.
6. Connect the IOIO OTG to the smartphone with the usb cables. 
7. Install the Flyver RC app on the second Android smartphone. 
8. Connect both phones to the same wifi network. 
9. Plugin the quadcopter battery. Hello Flyver should start and the smartphone should start charging. If not, make sure that the IOIO OTG is powered, smartphone is not in debug mode.
10. On the Flyver RC app, select options and enter the IP address of the Hello Flyver App. 
11. On the Flyver RC app, click on the connection button. Wait until you receive notification for the established connection. 
12. Push the RC app joystick up until the motors start to rotate. /Make sure that you don't have the propellers on while doing this for the first time./
13. You could set the appropriate PID settings in the options of the RC App and start flying. 

/Detailed procedure will be available./

## Vocabulary: 
* **Core Apps** - Flyver applications running on the drone itself. This is a unique concept which will allow you to write autonomous application without the need of ground control station, telemetry. Think locally executed orientation, computer vision, cloud services. 
* **RC Apps** - The remote control applications are executed out of the drone. Think different interfaces to interact with your drone.  
* **ARF Kit** - Almost ready to fly, includes frame, motors,ESCs, power supply board. 