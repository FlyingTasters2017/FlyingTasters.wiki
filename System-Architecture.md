# Problem definition

ESA is focusing on the control of multiple, cooperating satellites in autonomous formations that operate together to accomplish a variety of science objectives. Therefore, formation flying typically involves active, real-time, closed-loop control of these satellites in the formation.  

ESA’s primary focus for formation flying technology is TASTE which is a process supporting the creation of systems using formal models and automatic code generation. The TASTE process encourages a combined use of modeling and coding languages depending on the nature of the function – the toolset is then responsible for making them talk together at runtime. 

# Goal and objectives
1. Design and implementation of reusable building blocks to implement UAV flight and ground control software using the TASTE MBSE environment
2. Demonstrate the capabilities (and limitations) of the software on the CrazyFlie platform, with a focus on both ground control and UAV autonomy features.
3. Definition and implementation of a formation flying scenario
 
#### The main challenges are: 
* Auto Mission: Control movement of the formation with centralized control
* Quadcopter autonomous behavior
* Ground to quadcopter communication
* Quadcopter safety & environment security
* Limited resources of the quadcopter 
* Scalability of the solution

## Deployment view
The deployment view diagram reflects our prototype architecture with main components 

![interface view 3](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/taste-socket-control3.PNG)

### Resulting architecture (dummy2)
Description of the architecture, reasoning on how its elements satisfy nonfunctional aspects
The following figure shows a function-oriented architecture of the prototype modeled with a graphical tool included in TASTE. The prototype design includes the following functions: 

![The Architecture diagram](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/tSA_storages.PNG)

* Supervisors (purple boxes) 
* Sensors (blue boxes)  
* Data storage and processing functions (yellow boxes) 
* GUI (green box) 

The main idea is to use functions as building blocks that connections can be defined between required and provided interfaces to express the logical functional dependencies inside the system. We specify the activation condition of each interface, its timing constraints, the messages it carries, and if it is an entry point for a shared resource in the supervisors.
The System Supervisor determines in which state the system is and how to handle certain events. These events can either come from the system itself or from the user (through the GUI). 

Through measurements, we get information of the world. This also includes the positions (and derivatives of it) of the drones. With data processing, this information can become more reliable. However, some processing methods (such as Kalman) may need some knowledge about the history of the environment, i.e. it needs a memory of the world. To do this, some data needs to be stored in order to be retrieved at a later time. 

Mission Safety takes all information from the world and determines whether the system behavior is still safe. Inside mission safety, there are a lot of safety checks which can either be passed or failed. For instance, if we know where the walls of our test environment are, we can determine a threshold away from these walls. Let’s say one safety requirement is that the drones need to be at least 25cm away from the wall. If this requirement is violated, the safety check is not passed. This safety violation can be passed to the output ‘world events’. These events are predefined and can either be true or false. These events are handled by the System Supervisor.

## Evolution of the design
The architecture diagram reflects our 

### Design 1 
description

### Design 2
description 