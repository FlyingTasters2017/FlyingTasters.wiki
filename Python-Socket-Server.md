The PythonSocketServer is the bridge between TASTE and BitCraze crazyflie library. It is a python (version 3) code that inherits from [threading.Thread](https://docs.python.org/3/library/threading.html) class. It will create a separate thread for each provided Crazyflie URI link. The main thread of the program creates a socket connection with TASTE, listens to incoming messages and sends IMU data from each Crazyflie. When it receives command messages from TASTE, it directs the Telecommands(TC) to its respective Crazyflie.

The PythonSocketServer was built on top of [ramp.py](https://github.com/bitcraze/crazyflie-lib-python/blob/master/examples/ramp.py) and [basiclog.py](https://github.com/bitcraze/crazyflie-lib-python/blob/master/examples/basiclog.py) examples described 
[here]( https://github.com/FlyingTasters2017/FlyingTasters/wiki/Drone-firmware), so the main idea remains the same. The python server uses the Bitcraze Crazyflie library ([cflib](https://github.com/bitcraze/crazyflie-lib-python)). What is introduced, is connection over sockets. In the main function, a socket object is created following the steps [here](https://docs.python.org/3.4/library/socket.html#socket-objects). A random non-privileged port and an address are set, the port is bound to the address, and is being used afterwards.
Data are received from the socket, then they are separated and converted from network to host byte order. Before sent to the drone, it is checked, whether data have value within a certain range.
Before the program exits, it unbinds the port and deletes the socket. 

**Structure of JSON messages**  
Messages that are being exchanged between C and Python comply with JSON rules.
From C to Python a typical message from a single drone has the following form:  

`{"uri” : “radio://0/83/2M”. “thrust” : “35000.45”, “roll” : “13.58”, “pitch” : “44.82”, “yawrate” : “14.34”}`  

From Python to C a typical message looks like this:  

`{“drone” : {"uri” : “radio://0/83/2M”. “range.zrange” : “1”, “stabilizer.roll” : “13.58”, “stabilizer.pitch” : “44.82”, “stabilizer.yaw” : “14.34”}`  

When multiple drones are used, all messages are combined and sent together as one single JSON message. If three drones are used for example, then the message is in the following form:  

`[ object1, object2 , object2 ]`  

where each of these objects follows the structure mentioned before.

