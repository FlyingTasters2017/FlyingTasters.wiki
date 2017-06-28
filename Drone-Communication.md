The Crazyflie communication stack is divided into three layers:
*,+Module: End receiving service of data
*,+CRTP: Protocol for communication
*,+Link: Physical communication link
Each layer communicates on a logical level with the same layer on the other side.
