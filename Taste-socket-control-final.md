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

* **printTime [RI]:** [Timer](#Timer)
* **processData[RI]:** [PixyProcess](#PixyProcess)
* **pulse [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **readStabilizerSendThrust [RI]:** [socketClient](#socketClient)
* **takeoff [RI]:** [cClient](#cClient)

### PixyProcess

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **getPosition [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **processData[PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### socketClient

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **controlAction [RI]:** [controller](#controller)
* **controlAction2 [RI]:** [controller2](#controller2)
* **controlAction3 [RI]:** [controller3](#controller3)
* **getPosition [RI]:** [PixyProcess](#PixyProcess)
* **getReference [RI]:** [trajectoryGen](#trajectoryGen)
* **readStabilizerSendThrust [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

It has a similar functions to other prototypes of socketClient: [A](link-to-A), [B](link-to-B).

### Timer

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **printTime [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### trajectoryGen

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **getReference [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla