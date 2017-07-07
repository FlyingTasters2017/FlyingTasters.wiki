This manual is intended to help developers who want to contribute to this project. This page will help you navigate easily through the documentation and help you set up the development environment. 

* All the necessary installation and configuration steps are described in the [User's manual](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/README.md#users-manual) 
* Prototypes - on this page you can find different prototypes that were created during the development process of this system. 
* Working prototype - the working prototypes are listed on this [link](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Prototypes#bottom-up-approach-prototypes). The [first](https://github.com/FlyingTasters2017/FlyingTasters/wiki/taste-socket-control4) working prototype achieves control of one drone from the ground. The [second](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Taste-socket-control-final) prototype achieves formation flying of three drones. The drones are following a predefined path in the ground control.
* Further development - for further development we suggest that the developers reuse the control from our working prototype. As enhancement we suggest to have a look at the [architectural prototypes](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Prototypes#system-architecture-prototypes). Another suggestion from our team is to have the control on board of the drones themselves. This approach will eliminate all the communications delays between the ground and the drones. Reference to a prototype that explores this approach is described [here](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Prototypes#on-board-control-prototype).

*** 
## **Configuration guides**
This chapter describes some important configuration guides. All of this guides are linked from the [User's manual](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/README.md#users-manual).

#### **Configuring the radio dongle**

If your are running FlyingTasters on a Linux machine you can go ahead directly. Follow these steps if you are running FlyingTasters from the TASTE [virtual machine](http://taste.tuxfamily.org/wiki/index.php?title=Virtual_Machine)

* Install the [Zadig Crazyradio Windows USB driver](https://wiki.bitcraze.io/doc:crazyradio:install_windows_zadig) and follow the steps.
* Plug the dongle into the PC.
* Instruct your virtual machine to recognize the USB dongle. To do so, select Devices -> USB -> Bitcraze Crazyradio PA USB Dongle [0053] from the Menu Bar.

Final steps on Linux

* Complete the Linux [installation](https://github.com/bitcraze/crazyflie-clients-python/blob/master/README.md#linux)

> Remark: In order to verify that you are connected with the dongle look for the yellow light on it.

#### **Configuring the Pixy camera**

In order to access the Pixy camera and its functionality from the code developed in TASTE, please make sure you install the required libraries in your machine. [Click here to access](http://cmucam.org/projects/cmucam5/wiki/Building_the_libpixyusb_example_on_Linux) .

 > **WARNING**
 > 
> Before building the **libpixyusb** library you need to do these two additional steps:
> 
> First go to the directory where you downloaded the pixy library and 
> * Open the file `../pixy/src/common/inc/pixydefs.h` . 
> * Find the line which makes reference to the **libusb** header file: `#include "libusb.h"` . 
> * Replace it with the proper value: `#include "libusb-1.0/libusb.h"` .
> 
> Then,
> * Open the file `../pixy/src/host/libpixyusb/include/pixy.h` .
> * Since C doesn't support structs with declared functions, comment or remove the **print** function in the **Block** definition 

#### **Training the Pixy cam**
Detailed tutorial for the training of the camera is available online [here](http://cmucam.org/projects/cmucam5/wiki/Teach_Pixy_an_Object_2). More information related on the training of the camera is presented in the [position detection documentation.](Position-Detection)

#### **Using the Pixy camera in TASTE**

The libraries you installed in above-mentioned steps need to be linked in TASTE. You will be able to right-click on the function, in which you are going to implement your own code communicating with Pixy camera, select "Edit Properties" and see this: 

![external library](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/external_lib1.jpg)

Link options will look like this: `linker-option:"-L /usr/local/lib/ -lpixyusb -lboost_system -lboost_chrono -lusb-1.0 -lboost_thread -lstdc++"`

