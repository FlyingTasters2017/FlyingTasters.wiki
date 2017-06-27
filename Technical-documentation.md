The technical documentation reflects the design decisions made during the development of FlyingTasters. Two different approaches were followed, a top-down and a bottom-up approach, both aiming to have similar results and contributing to each other during the development phase. Integration between them is still an ongoing task.

## Terminology

In order to prevent confusion about certain terms you can check the [**Glossary**](Glossary) with the most used terms in the FlyingTasters project. Also, find the list of the most relevant [**Acronyms**](acronyms).

## System Architecture

brief description of the final architecture

## Drone communication
In electronic systems and computing, firmware is a type of software that provides control, monitoring and data manipulation of engineered products and systems. Typical examples of devices containing firmware are embedded systems, computers, and mobile phones. The firmware contained in these devices provides the low-level control program for the device.

brief description of socket server/TASTE communication and the message queue
* link to a page with more in-depth description of the implementation. How it fits in TASTE and everything else.
* Make reference to setup guide.
* Make references to the prototypes that use this communication. And make sure those examples can be reproduced.

## Camera communication

brief description of pixy communication
* link to a page with more in-depth description of the implementation. How it fits in TASTE and everything else.
* Make reference to setup guide.
* Make references to the prototypes that use this communication. And make sure those examples can be reproduced.

## Drones firmware

In electronic systems and computing, firmware is a type of software that provides control, monitoring and data manipulation of engineered products and systems. Typical examples of devices containing firmware are embedded systems, computers, and mobile phones. The firmware contained in these devices provides the low-level control program for the device. Bitcraze crazyflie comes with its own firmware, Crazyflie 2.0.

* link to a page with more in-depth description of the process. How it fits in TASTE and everything else. Why we didn't do it completely.
* Make reference to setup guide (load official firmware and Adacore)
* Make references to the prototypes that use this firmware. And make sure those examples can be reproduced or at least add an explanation on why they cant be executed.

## Safety measures

description on how the Safety measures were designed, 
* references to the prototypes that use it
* reference to the related architecture elements
* maybe a diagram of the desired output (visual explanation of the algorithm)

## Trajectory generation

description on how the trajectory generation was designed, maybe a picture of the simulink model
* references to the prototypes that use it
* maybe a diagram of the desired output (visual explanation of the algorithm)

## Ground control

description on how the Ground control was designed, maybe a picture of the simulink model
* references to the prototypes that use it
* maybe a diagram of the desired output (visual explanation of the algorithm)

## On board drone control

description on how the On board drone control was designed, maybe a picture of the simulink model
* reference to the upload firmware setup guide
* references to the prototypes that use it, or an explanation for why we don't use it
* maybe a diagram of the desired output (visual explanation of the algorithm)
