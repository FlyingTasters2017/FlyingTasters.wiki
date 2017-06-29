Setting up a FlyingTasters instance is a X step process.
* Index
* [Configuring the Pixy camera](#configuring-the-pixy-camera)
* [Configuring the radio dongle](#configuring-the-radio-dongle)
* [Configuring the JLink](#configuring-the-jlink)

## **something**

*** 

## **Training the pixicam**
The detailed tutorial for the teaching of the camera is available online [here](https://youtu.be/7znEmgYZXL0).The more information related on the training of the camera is presented more in the [position detection documentation.](Position-Detection#object-teaching-and-configuring-the-camera)

## **Configuring the radio dongle**

If your are running FlyingTasters on a Linux machine you can go [directly](#Configuring-on-Linux). Follow these steps if you are running FlyingTasters from the TASTE [virtual machine](http://taste.tuxfamily.org/wiki/index.php?title=Virtual_Machine)

* Install the [Zadig Crazyradio Windows USB driver](https://wiki.bitcraze.io/doc:crazyradio:install_windows_zadig) and follow the steps.
* Plug the dongle into the PC.
* Instruct your virtual machine to recognize the USB dongle.

### Final steps on Linux

* Complete the Linux [installation](https://github.com/bitcraze/crazyflie-clients-python/blob/master/README.md#linux)

> Remark: In order to verify that you are connected with the dongle look for the yellow light on it.

## **Configuring the Pixy camera**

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

 
## **Using the Pixy camera in TASTE**

The libraries you installed in above-mentioned steps need to be linked in TASTE. You will be able to right-click on the function, in which you are going to implement your own code communicating with Pixy camera, select "Edit Properties" and see this: 

![external library](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/external_lib1.jpg)

Link options will look like this: `linker-option:"-L /usr/local/lib/ -lpixyusb -lboost_system -lboost_chrono -lusb-1.0 -lboost_thread -lstdc++"`


*** 
## **Configuring a mission.**
*** 
## **Running the mission**
.
.
.


Once you have FlyingTasters running you can do more things.

1. Adding new drones to FlyingTasters