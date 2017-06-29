This prototype demonstrates a formation flying scenario for up to 3 CrazyFlies. PixyCam is used as a positioning system for getting the x and y position of the crazyFlies. The crazyFlies are identified by the PixyCam with help of different colored markers placed on top of them. The different colors used for the markers were red, blue and green. The height information of the drone is obtained from the z Range laser sensor installed on each drone. The communication with crazyFlies is done via sockets. The socket server was implemented in Python [link]. The socket client was implemented in C inside the taste model. 


## Interface view

![Interface view](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/taste-socket-control-final.JPG)

## Main functions

### Pixycam

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **printTime [RI]:** [Timer](#timer)
* **processData[RI]:** [PixyProcess](#pixyprocess)
* **pulse [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **readStabilizerSendThrust [RI]:** [socketClient](#socketclient)
* **takeoff [RI]:** [cClient](#cclient)

### controller

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **controlAction [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### controller2

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **controlAction2 [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### controller3

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **controlAction3 [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla



### PixyProcess

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **getPosition [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **processData[PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### socketClient

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **controlAction [RI]:** [controller](#controller)
* **controlAction2 [RI]:** [controller2](#controller2)
* **controlAction3 [RI]:** [controller3](#controller3)
* **getPosition [RI]:** [PixyProcess](#pixyprocess)
* **getReference [RI]:** [trajectoryGen](#trajectorygen)
* **readStabilizerSendThrust [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

It has a similar functions to other prototypes of socketClient: [A](link-to-A), [B](link-to-B).

### Timer

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **printTime [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### trajectoryGen

The "trajactoryGen" block contains code programmed in C to generate the required trajectories of three drones for formation flying. 

* **getReference [PI]:** The "getReference" function calculates the reference points for three different drones based on either the current position of drones or time in every loop.  