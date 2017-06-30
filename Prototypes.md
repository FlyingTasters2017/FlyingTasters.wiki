Several existing prototypes, organized in these categories. Beginning of the development we describe the system logical architecture and interfaces with ASN.1 and AADL. To understand TASTE datatypes go [here](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/ArchitectTeam/integration1_noClocks/DataView.asn) (datatypes)



## Drone communication prototypes
* [PythonSocketServer](Python-Socket-Server) - Python server to carry communication with the radio dongle.

## Camera communication prototypes
* [pixyData](pixy-data) - Prototype for accessing the PixyCam.

## Bottom-up approach prototypes
* [taste-socket-control4](taste-socket-control4)
Prototype for communication using the socket-client v4 integrated with the PixyCam.
* [taste-socket control final](Taste-socket-control-final) Prototype for communication using the socket-client v4 integrated with the PixyCam.

## System Architecture prototypes
* [SysArch](SysArch) - Prototype to test interaction between function block. In this prototype, one integer number is sent over all the interfaces. Inside the functions, we print messages to the terminal to check if the data is sent through the entire architecture.
* [SysArch_SharedWM](SysArch_SharedWM) - Prototype to test the interaction between components and adding a shared World Model component. Instead of using two storage blocks, as seen in SysArch, it was decided that this storage is a function inside the World Model. Therefore, the World Model can be accessed by all supervisors to store and retrieve data.
* [Integrated Architecture](Integrated-architecture) - In this version of the architecture we implemented the functionality of the system in SysArch_SharedWM. The data types are changed from an integer to custom data types. 

# Issues
During testing on the native Debian machine, we encountered problems with cyclic interfaces. When we removed these interfaces from the supervisors, some interfaces needed to be switched. For instance, instead of the System Supervisor asking for world data at each clock cycle, this data is now provided whenever it is available. Another problem was implementing the controller in Simulink. When a function is written in Simulink, there can only be one interface towards this block. To overcome this problem, we added an extra block to pass the control data from the control block towards Houston. Next, we faced a problem with the Mission Sensor (MS) Supervisor towards the MS Communication block. Since this last block uses an infinite loop to retrieve data, the MS Supervisor was not able to switch states ones this function is called. Therefore we added an extra block to be called by the MS Supervisor. This block would then call the MS Communication. In this way, the new block would be stuck in the infinite loop while the MS Supervisor was able to fulfill his task correctly. The datatypes and functions in this architecture are set up to handle multiple drones. The architecture was tested on the drone. We were able to receive data and send control inputs. However, there were some timing issues between receiving and sending data. We received data at approximately 50 Hz while we could only send inputs once every couple of seconds. We saw lift off, but the control was not stable. We think this could have something to do with the communication between the supervisors.