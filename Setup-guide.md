Setting up a FlyingTasters instance is a X step process.
* Index
* [Configuring the Pixy camera](#Configuring-the-Pixy-camera)
* [Configuring the radio dongle](#Configuring-the-radio-dongle)
* [Configuring the JLink](#Configuring-the-JLink)

## **something**

*** 

## **Training the pixicam**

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

 
### **Running on TASTE**
The libraries you installed in above-mentioned steps need to be linked in TASTE. You will be able to right-click on the function, in which you are going to implement your own code communicating with Pixy camera, select "Edit Properties" and see this: 

![external library](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/external_lib1.jpg)

Link options will look like this: `linker-option:"-L /usr/local/lib/ -lpixyusb -lboost_system -lboost_chrono -lusb-1.0 -lboost_thread -lstdc++"`

## **Configuring the JLink**

Download software:

Link to download J-Link software: 
  	-> https://www.segger.com/downloads/jlink
Version to download:
 	-> J-Link Software and documentation pack for Linux, DEB Installer, 32-bit (v6.16a)


Command-line interface:

1/ Open two terminal windows
2/ Run in the first window the following command (to enable j-link) :
	-> JLinkGDBServer -device STM32F405RG -if SWD

(Now GDB is now waiting for connection being established)
3/ On the other window, to establish the gdb connection, go into the Taste application folder, and then run this:
               -> arm-eabi-gdb binary/binaries/cortex_m_partition


Now, you have entered the gdb interface

1/ First set the TCP/IP port with:
               -> tar extended-remote :2331

2/ Then load the firmware into the RAM memory (no flash here, just in RAM)
               -> load binary/binaries/cortex_m_partition

3/ Then reset the crazyflie :
               -> monitor reset

4/ Optional : If you want to execute your firmware as is, with no debugging stuff, just run the “continue” command : 
               -> c



Debugging:

      In order to debug your code, and be able to script your debugging sessions, you have to be familiar with breakpoints. It is a convenient way of stopping your program on a specific functions or line, and print some info you want to print. And also see if your program reaches the line you are targeting.

To set a breakpoint, do the following:

	b filename:line  

Example : b foobar.c:42

Now, if you continue (with “c” command), your program will break on the line you specified, if that line is actually reached.

	With breakpoints, you can also set “commands”, which are used to not stop your program. Useful for scripts.
To do so, first write this command:
	commands breakpoint_number

Example: commands 1

Then you have to write several commands to setup the command:
1/ silent
2/ Optional: echo My_text
3/ Optional: p My_Variable_Name
4/ c
5/ end

This bunch of commands tells gdb to not display any garbage and useless messages, then print some text (for cosmetics), then print the variable you want. You can print several variables as well, just add other lines like item 3.
Then important thing, you tell gdb to continue its execution. Like, if you put a breakpoint in a loop, it will not stop at first iteration but will carry on. Then final command (end) to tell gdb that you are done with your command.

Trick: when gdb prints value which takes a full screen size, it will stop execution and ask you if you want to continue or not. To enable the continuation of the execution, you just have to set the following command :
	set pagination off
Then you are all set ! Just run continue “c” and you are done . 
*** 
## **Configuring a mission.**
*** 
## **Running the mission**
.
.
.


Once you have FlyingTasters running you can do more things.

1. Adding new drones to FlyingTasters