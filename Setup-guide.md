Setting up a FlyingTasters instance is a X step process.
* Index
* [Configuring the Pixy camera](#Configuring-the-Pixy-camera)
* [Configuring the radio dongle](#Configuring-the-radio-dongle)
* [J-Link setup] (#J-Link setup)

## **something**

*** 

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
> * Since C doesn't support structs with declared functions, comment or remove the **print** function in the **Block** definition. 



*** 
## **Configuring a mission.**
*** 
## **Running the mission**
.
.
.


Once you have FlyingTasters running you can do more things.

1. Adding new drones to FlyingTasters