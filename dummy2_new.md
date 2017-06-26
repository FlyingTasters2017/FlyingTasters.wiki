Prototype for communication using the socket-client v4 integrated with the PixyCam.


## Interface view
![Dummy2_new](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/dummy2_new.JPG)

## Main functions

### ASD_Storage

TBW

* **store_ASD [PI]:** TBW
* **get_ASD_storage [PI]:** TBW

### MSD_Storage
TBW

* **store_MSD [PI]:** TBW
* **get_MSD_storage [PI]:** TBW

### cClient

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **takeoff [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### controller

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **controlAction [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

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