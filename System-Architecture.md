## Problem definition

ESA is focusing on the control of multiple, cooperating satellites in autonomous formations that operate together to accomplish a variety of science objectives. Therefore, formation flying typically involves active, real-time, closed-loop control of these satellites in the formation.  

ESA’s focus for formation flying technology is TASTE which is a process supporting the creation of systems using formal models and automatic code generation. The TASTE process encourages a combined use of modeling and coding languages depending on the nature of the function – the toolset is then responsible for making them talk together at runtime. 

## Goal and objectives
1. Design and implementation of reusable building blocks to implement UAV flight and ground control software using the TASTE MBSE environment
2. Demonstrate the capabilities (and limitations) of the software on the CrazyFlie platform, with a focus on both ground control and UAV autonomy features.
3. Definition and implementation of a formation flying scenario
 
### The main challenges are: 
* Auto Mission: Control movement of the formation with centralized control
* Quadcopter autonomous behavior
* Ground to quadcopter communication
* Quadcopter safety & environment security
* Limited resources of the quadcopter 
* Scalability of the solution

## Prototype Overview
The following figure reflects our prototype with main components.  
TASTE tool allows specifying the system deployment, by mapping the functions that were captured in the interface view editor on hardware components. Using this opportunity, the prototype itself is deployed on native Debian OS (x86.linux32).

![deployment view](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/deployment%20view.jpg)

As can be seen in the figure there are some middleware libraries and PythonSocketServer, they provide infrastructure for the development in our prototype.  

Pixy camera serves as a mission sensor and libpixyusb libraries are used in order to access the camera and these libraries provide API for communicating with Pixy over USB. 

The PythonSocketServer is intended to be used to communicate with and control a Crazyflie quadcopter and it is the bridge between TASTE and BitCraze crazyflie library. The main thread of the program creates a socket connection with TASTE, listens to incoming messages and sends IMU data from each quadcopter. When it receives command messages from TASTE, it directs the Telecommands(TC) to its respective Crazyflie.

## Resulting TASTE Architecture

The following figure shows a function-oriented architecture of the prototype modeled with a graphical tool included in TASTE. The prototype design includes the following functions: 

![The Architecture diagram ](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/SA_sharedWM.PNG)

* Supervisors (green boxes) 
* Sensors (pink boxes)  
* Data storage and processing functions (yellow boxes) 
* GUI (blue box) 

The main idea is to use functions as building blocks that connections can be defined between required and provided interfaces to express the logical functional dependencies inside the system. We specify the activation condition of each interface in the supervisors, its timing constraints, the messages it carries, and if it is an entry point for a shared resource. The System Supervisor determines in which state the system is and how to handle certain events. These events can either come from the system itself or from the user (through the GUI). 

Through sensors on the quadcopters and Pixy camera in the test area, we get information of the world. This includes the positions (and derivatives of it) of the drones and borders of the test area. With data processing, this information can become more reliable. In the data processing functions, we can implement some fusion methods (such as Kalman) to reduce the noise of data from the sensors or possible hazardous conditions like weather condition. 

Mission Safety takes all information from the world and determines whether the system behavior is still safe. Inside Mission Safety, there are several safety checks which can happen during the mission flight. For instance, let’s say one safety requirement is that the drones need to be at least 25cm away from the borders of the test environment. If this requirement is violated, safety actions can be passed to the output ‘safety interrupts’. These actions are handled by the System Supervisor and determine the system reactions during the emergency cases.

The architect components must enable and efficient performance in system-wide communication and coordination among drones.   
One of the important aspects in our prototype is the concurrency management and flexible deployment of the blocks. We base our design on the idea of having three main concurrent processes: obtaining data from the drones, obtaining data from the mission sensors (camera) and producing commands to send to the drones. 

The toolchain handles the complexity of creating and managing processes and threads, as well as their synchronization and communications mechanisms. This allows grouping the activities performed by different blocks according to their timing requirements since regions of different blocks can be assigned to the same thread and it allows possibilities to deploy the blocks whether in the PC or drone itself.

## Evolution of the design
The architecture diagram reflects our 

### Design 1 
description

### Design 2
description 