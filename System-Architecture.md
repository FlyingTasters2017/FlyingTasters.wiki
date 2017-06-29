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

## System Overview
The following figure reflects our prototype with main components 

![deployment view](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/deployment%20view.jpg)

## Resulting architecture (dummy2)
Description of the architecture, reasoning on how its elements satisfy nonfunctional aspects
The following figure shows a function-oriented architecture of the prototype modeled with a graphical tool included in TASTE. The prototype design includes the following functions: 

![The Architecture diagram](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/FlyingTasters/images/SA_sharedWM.PNG)

* Supervisors (green boxes) 
* Sensors (pink boxes)  
* Data storage and processing functions (yellow boxes) 
* GUI (blue box) 

The main idea is to use functions as building blocks that connections can be defined between required and provided interfaces to express the logical functional dependencies inside the system. We specify the activation condition of each interface in the supervisors, its timing constraints, the messages it carries, and if it is an entry point for a shared resource. The System Supervisor determines in which state the system is and how to handle certain events. These events can either come from the system itself or from the user (through the GUI). 

Through sensors on the quadcopters and Pixy camera in the test area, we get information of the world. This includes the positions (and derivatives of it) of the drones and borders of the test area. With data processing, this information can become more reliable. inside in the ASD, MSD processing functions, we can implement some fusion methods (such as Kalman) to reduce the noise of data from the sensors or possible hazardous conditions like weather condition. 

Mission Safety takes all information from the world and determines whether the system behavior is still safe. Inside mission safety, there are several safety checks which can happen during the mission flight. For instance, let’s say one safety requirement is that the drones need to be at least 25cm away from the borders of the test environment. If this requirement is violated, safety actions can be passed to the output ‘safety interrupts’. These actions are handled by the System Supervisor and determine the system reactions during the emergency cases.

The architect components must enable and efficient performance in system-wide communication and coordination among drones.   

One of the most differentiating aspects of our approach in our opinion is the concurrency management and flexible deployment of the application. By means of the orthogonal regions, it is possible to define potential internal concurrency in the components. The transformation that generates the deployment model handles all the distribution complexity to application developers. The deployment view allows distributing the execution of the orthogonal regions in
different threads. This allows grouping the activities performed by different blocks according to their timing requirements since regions of different blocks can be assigned to the same thread. The toolchain hides all the complexity of creating and managing processes and threads, as well as their synchronization and communications
mechanisms, but at the same time allows developers to define their number, the activities that they should execute and their periods of execution.


## Evolution of the design
The architecture diagram reflects our 

### Design 1 
description

### Design 2
description 