Setting up a FlyingTasters instance is a X step process.
* Index
* [Communicating with the Pixy camera](#Communicating-with-the-Pixy-camera)

### **something**

*** 
### **Communicating with the Pixy camera**

In order to access the Pixy camera and its functionality from the code developed in TASTE, please make sure you install the required libraries in your machine. [Click here to access](http://cmucam.org/projects/cmucam5/wiki/Building_the_libpixyusb_example_on_Linux) .

# **WARNING**

Before building the **libpixyusb** library you need to do these two additional steps:

First go to the directory where you downloaded the pixy library and 
* Open the file `../pixy/src/common/inc/pixydefs.h` . 
* Find the line which makes reference to the **libusb** header file: `#include "libusb.h"` . 
* Replace it with the proper value: `#include "libusb-1.0/libusb.h"` .

Then,
* Open the file `../pixy/src/host/libpixyusb/include/pixy.h` .
* Since C doesn't support structs with declared functions, comment or remove the **print** function in the **Block** definition. 

*** 
### **Configuring a mission.**
*** 
### **Running the mission**
.
.
.


Once you have FlyingTasters running you can do more things.

1. Adding new drones to FlyingTasters