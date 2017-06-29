The technical documentation reflects the design decisions made during the development of FlyingTasters. Two different approaches were followed, a top-down and a bottom-up approach, both aiming to have similar results and contributing to each other during the development phase. Integration between them is still an ongoing task.

## Terminology

In order to prevent confusion about certain terms you can check the [**Glossary**](Glossary) with the most used terms in the FlyingTasters project. Also, find the list of the most relevant [**Acronyms**](acronyms).

## [System Architecture](System-Architecture)

brief description of the final architecture

## Drone communication

The Crazyflie firmware supports multiple drone communication with one radio dongle. The first step of the communication is to set each drone to have a unique URI link. Using the default address that was set it was possible to send commands and also receive log data from multiple drones. The addresses in this radio chip are a bit like MAC addresses, they discriminate packets on the same channel. [Read more.](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Drone-Communication)

## Camera communication

[Pixy CMU cam 5](http://www.cmucam.org/projects/cmucam5) is selected among other [suggestions of positioning systems](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Positioning-System).  

Pixy has three separate methods of communication:
* Serial: this includes SPI, I2C and UART interfaces. The serial interfaces all use a simplified protocol with a small code and memory footprint. The code is simple to port to different microcontrollers. This is the method that is used for communication with Arduino. Using the serial protocol, Pixy sends complete information about what it detects, and it accepts simple commands for setting the pan/tilt servos, etc.
* USB: the USB interface is intended for microcontrollers that have more memory resources (RAM and flash). The code for the USB protocol has a larger memory footprint. This is the method that is used to talk to the Raspberry Pi and BeagleBone Black, and it is used by PixyMon to stream live video and read/write configuration information.
* Analog/digital: this is the simplest interface and doesn't even have a protocol.   


Since our prototype is based on Linux, we chose USB as an interface to talk to Pixy camera. The [libpixyusb](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Setup-guide) provides a software application programming interface (API) for communicating with Pixy over USB. [Read more.](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Camera-communication)  


## Drones firmware

In electronic systems and computing, firmware is a type of software that provides control, monitoring and data manipulation of engineered products and systems. Typical examples of devices containing firmware are embedded systems, computers, and mobile phones. The firmware contained in these devices provides the low-level control program for the device. Bitcraze crazyflie comes with its own firmware, Crazyflie 2.0. [Read more.](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Drone-firmware)

## Safety measures

description on how the Safety measures were designed, 
* references to the prototypes that use it
* reference to the related architecture elements
* maybe a diagram of the desired output (visual explanation of the algorithm)

## Trajectory generation

The basic idea of the trajectory generation is to provide the reference points to the controller from predefined data points every loop. Additionally, by counting the running time, the moment to update the next point can be controlled.
![dsf](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.html#R7VdNc5swEP01HNMBBNg51q7dHpqZzLgzTY8yrEGNYKkQNu6vr0ASmBBnkn7FMy0XtG939bFvn7Adssyb94KW2Q0mwB3fTRqHvHN833P9UL1a5KiR0J9rIBUsMUEDsGHfwWYatGYJVKNAicglK8dgjEUBsRxhVAg8jMN2yMerljSFCbCJKZ%2Bin1kiM43OQ3fAPwBLM7uy5xrPlsb3qcC6MOs5Ptl1j3bn1M5l4quMJng4gcjKIUuBKPUob5bA29rasum89Rlvv28BhXxOQriNtnHs7maBD5R40ZUhrpJHWwtIVGmMiUJmmGJB%2BWpAF915oZ3RVVYmc66GnhpCw%2BTdyfhLG%2FImbK1CiuOdyegM7fNb51eQ8miagtYSFTQs%2FBGxNFNWUuA9LJGj6LZK3O7pPZa6NlYfqz3L2UoZqMJaxHCmPL5pRipSkGdigp5HpQ%2FAHNTpVI4ATiXbj9enplHTPm4gSw0MX8%2FkzmxuT3kNtv0irra52KE65Cmr0bcareOq6kr9VgV4YdkMTjVK2%2FetgAR2rFAU%2B%2B4tskJWykVzxcOi2FalDuU6Za3X0pmTZhpapSXlkDEJm5J25T6oq2TcPr04XkI2aU%2FFOD%2BJXHePwlNBE6b4tr4CC%2Bh3uQchoXm6O6asmoS50bO577zI2Ifh9vCs5rOTm8PG%2FdY%2BiF5Xw7ML1zC5ZA2TP6ThTywH8V%2B1T6q2t19FtbO%2Fo9oLFuavis6kdl%2BogeQgeMByEI6n0BeByXpAYL%2BNn%2BM0mKj5hjWP6fAfEdxEce5UcdePCO765YJT5vAzWnM5%2FFchqx8%3D)
* The example of generating trajectory for single drone can be found in [Taste socket control4](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Taste-socket-control4)
* The example of generation trajectory for three drones can be found in [Taste socket control final](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Taste-socket-control-final)

## Ground control

description on how the Ground control was designed, maybe a picture of the simulink model
* references to the prototypes that use it
* maybe a diagram of the desired output (visual explanation of the algorithm)

## On board drone control

description on how the On board drone control was designed, maybe a picture of the simulink model
* reference to the upload firmware setup guide
* references to the prototypes that use it, or an explanation for why we don't use it
* maybe a diagram of the desired output (visual explanation of the algorithm)
