How To: Setup Flyver with Drone ARF Kit or Flyver DevKit

ARF = Almost Ready to Fly
ARF kits are like a lego kits for grown ups. 
Includes: Frame, motors, electronic speed controllers (ESCs), power supply board, propellers. 
Does NOT include: autopilot, radio (RX/TX), battery. 

Flyver DevKit comes with DJI Flamewheel F330 or F440 ARF kit + IOIO OTG board. 

### Hardware:
* Quadcopter ARF Kit
* [IOIO OTG Board](https://github.com/ytai/ioio/wiki) - Connects the smartphone to the hardware
* [Good Android Phone](https://github.com/flyver/Flyver-SDK/wiki/-5--Requirements-for-SmartDrone-Core-Android-Phone) - Used as the brain of Flyver
* Any Android Phone - Used as a remote control for the drone
* Plastic smartphone case - to be attached to the frame. 

### Procedure:   
1. Assemble the ARF Kit    
There are many online resources of how to assemble an ARF Kit and especially of those of the DJI model. 
The process for F330 and F450 is identical.       

How to assemble Flywheel F330/F450: [Video Here](http://goo.gl/7jaHbx)       

2. Connect the IOIO OTG       
After the assembly of the ARF kit, the IOIO Board has to be connected.       
Schematics: 
![Schematics](https://github.com/flyver/Flyver-SDK/blob/master/hardware/connections.jpg)

3. Secure the smartphone case to the frame
With the flamewheel we recommend that the smartphone case is attached to the top plate of the frame facing forward. _Forward is the diagonal between the red arms._ 

4. Install the Hello Flyver App      
Install the Hello Flyver App you could find on the Flyver-Apps repo on a good Android phone.      
It is a good starting point to start playing with your drone and confirm that it runs properly. 

5. Install the Flyver RC App     
Flyver RC is used as a remote control for the Hello Flyver App. It should be installed on the second Android phone.    

6. Start playing!
  * Place your phone on board and connect it with the usb cable. 
  * Open the Flyver RC app
  * Connect the drone's battery. Hello Flyver App should start. 
  * Setup the phones into the same wifi network and add the IP setting into the Flyver RC app. 
  * You are ready to go. _Note that to control the pitch and roll of through the Flyver RC you need to constantly press the left-hand side button of the app. The app uses the motion of the RC phone to control the device. 