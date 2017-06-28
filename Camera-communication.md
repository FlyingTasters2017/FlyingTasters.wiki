[Pixy CMU cam 5](http://www.cmucam.org/projects/cmucam5) is selected among other [suggestions of positioning systems](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Positioning-System).  

Pixy has three separate methods of communication:
* Serial: this includes SPI, I2C and UART interfaces. The serial interfaces all use a simplified protocol with a small code and memory footprint. The code is simple to port to different microcontrollers. This is the method that is used for communication with Arduino. Using the serial protocol, Pixy sends complete information about what it detects, and it accepts simple commands for setting the pan/tilt servos, etc.
* USB: the USB interface is intended for microcontrollers that have more memory resources (RAM and flash). The code for the USB protocol has a larger memory footprint. This is the method that is used to talk to the Raspberry Pi and BeagleBone Black, and it is used by PixyMon to stream live video and read/write configuration information.
* Analog/digital: this is the simplest interface and doesn't even have a protocol.   


Since our prototype is based on Linux, we chose USB as an interface to talk to Pixy camera. The [libpixyusb](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Setup-guide#configuring-the-pixy-camera) provides a software application programming interface (API) for communicating with Pixy over USB.  

Using the TASTE virtual machine with the following specification:  
>Distributor ID: 	Debian  
>Description:    	Debian GNU/Linux 9.0 (stretch)  
>Release:           	9.0  
>Codename:      		stretch,  


we were unable to connect properly to the PixyCam. Whenever we tried to reach PixyMon from this virtual machine; it could detect a connection but was unable to further complete the connection as shown in the figure below.  

![pixyMon_GUI](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/1_PixyMon%20GUI_message.png) 
 
Connecting via different virtual machines but that did not work either. We did not investigate this problem further. Since, we were able to work effectively using a native Linux installation, we migrated away from the virtual machine and set up taste on a native Debian Stretch installation.   

### Implementation  in TASTE  
You can see the ["PixyData"](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Pixy-Data) small project as a quick start.    
The final prototype integrated with camera communication is found [here.](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Taste-socket-control-final)    
Pixy camera serves as a mission sensor in our project. [Here](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Integration) is how this is grounded in our system architecture. 

# References:  
http://cmucam.org/projects/cmucam5/wiki/ 

