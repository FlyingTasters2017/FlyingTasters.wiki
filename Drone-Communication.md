The Crazyflie communication stack is divided into three layers:
* Module: End receiving service of data
* CRTP: Protocol for communication
* Link: Physical communication link

Each layer communicates on a logical level with the same layer on the other side.


**CRTP **is the protocol used to communicate with Crazyflie and it stands for Crazy RealTime Protocol. The protocol permits to communicate independently with the copter subsystem and would have the capability to handle packet priorities.
CRTP is implemented in 3 layers:
