## Interface view

![Interface view](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/taste-socket-control-final.JPG)

## Main functions

### cClient

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **takeoff [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### controller

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **controlAction [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### controller2

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **controlAction2 [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### controller3

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **controlAction3 [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### Pixycam

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **printTime [RI]:** [Timer](#timer)
* **processData[RI]:** [PixyProcess](#pixyprocess)
* **pulse [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **readStabilizerSendThrust [RI]:** [socketClient](#socketclient)
* **takeoff [RI]:** [cClient](#cclient)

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