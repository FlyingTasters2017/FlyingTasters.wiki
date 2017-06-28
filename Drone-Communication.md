The Crazyflie communication stack is divided into three layers:
* **Module**: End receiving service of data
* **CRTP**: Protocol for communication
* **Link**: Physical communication link

Each layer communicates on a logical level with the same layer on the other side.

![Host to Crazyflie comminication](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/H_C.png)

**CRTP** is the protocol used to communicate with Crazyflie and it stands for Crazy RealTime Protocol. The protocol permits to communicate independently with the copter subsystem and would have the capability to handle packet priorities.
CRTP is implemented in 3 layers:

![CRTP](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/CRTP.png)

* **CRTP Link** is responsible for transferring the packets between the copter and the PC. It will typically handles packet size and error detection. 
* **CRTP Packet handling** delivers the packet to the right subsystem in the copter and in the PC control software. 
* **Application/ports** represents the subsystems that sends and receives messages.

The Crazyflie firmware supports multiple drone communication with one radio dongle. The first step of the communication is to set each drone to have a unique link Uri. Using the default address that was set it was possible to send commands and also receive log data from multiple drones. The addresses in this radio chip are a bit like MAC addresses, they discriminate packets on the same channel. 

The Crazyradio is configured in PTX mode which means that it will start all communication. If a device in PRX mode is on the same address, channel and data rate, the device will send back an acknowledgment packet that may contains data. There are nothing done yet for drone-to-drone communication. To do so, (we researched about it but couldn’t test it) switching the radio of the drone in PTX mode to send packets and switching back in PRX just after to receive will do the trick.

When a communication using one dongle is created, the communication bandwidth will be shared with all connected links. The current radio dongle implementation will divide the available bandwidth by the number of connected drones and we recommend to lower the amount of log messages from the drones to the radio dongle.

## Reference:

* [https://wiki.bitcraze.io/doc:crazyflie:dev:arch:communication](https://wiki.bitcraze.io/doc:crazyflie:dev:arch:communication)
* [https://wiki.bitcraze.io/projects:crazyflie:firmware:comm_protocol](https://wiki.bitcraze.io/projects:crazyflie:firmware:comm_protocol)
