During the procedure of implementing the drones flying in formation we split our work in order to face several topics thus different prototypes were created, organized in these categories. Beginning of the development we describe the system logical architecture and interfaces with ASN.1 and AADL.  To understand TASTE datatypes go [here](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/ArchitectTeam/integration1_noClocks/DataView.asn) (datatypes)



## Drone communication prototypes
* [PythonSocketServer](Python-Socket-Server) -  A Python (version 3) based socket server to carry communication with crazyflies using a radio dongle.

## Camera communication prototypes
* [pixyData](pixy-data) - The first prototype for accessing the [pixy camera](http://www.cmucam.org/projects/cmucam5) data wihtin the ennvironment of TASTE. 

## Bottom-up approach prototypes
* [taste-socket-control4](taste-socket-control4)
Prototype for communication using the socket-client v4 integrated with the PixyCam.

* [taste-socket control final](Taste-socket-control-final) Prototype for communication using the socket-client v4 integrated with the PixyCam.

## System Architecture prototypes
* [SysArch](SysArch) - Prototype to test interaction between function blocks. The idea behind it was the separation of concerns between three main processes that are expected to happen at the same time: data collection from the mission sensor (a camera), data collection from the agent (a drone) and the generation of new commands to send to the agent/drone.

* [SysArch_SharedWM](SysArch_SharedWM) - Prototype to test the interaction between components and adding a shared World Model component. Instead of using two storage blocks, as seen in SysArch, it was decided that this storage is a function inside the World Model. Therefore, the World Model can be accessed by all supervisors to store and retrieve data.

* [Integrated Architectures](Integrated-architecture) - In these versions of the architectures we implemented the functionality of the system in SysArch_SharedWM. The data types are changed from an integer to custom data types. In SysArch_Integrated_Single the data types and functions are implemented to control one drone, while SysArch_Integrated_Multiple would be able to control multiple drones.
