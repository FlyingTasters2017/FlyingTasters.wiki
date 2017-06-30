Prototype for communication using the socket-client v4 integrated with the PixyCam.

## Interface view
![Interface view](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/taste-socket-control4.JPG)

## Main functions

### cClient

The "cClient" block initialize necessary parameters which could be used by other blocks. 

* **takeoff [PI]:** This provided interface is regarded as a function which can be called by main block to initialize parameters 

### controller

The controller block is designed to calculate proper input command to drones based on the sensor information. 

* **controlAction [PI]:** This provided interface is the function that processed desired position data and current positions data. In every loop, this function send control command out to make the current positions of drones reach to the desired positions.

### Pixycam
This block contains the main process of system. Inside this block, different functions are called in certain order and combined together in while loop. 

* **printTime [RI]:** [Timer](#Timer)
* **processData[RI]:** [PixyProcess](#PixyProcess)
* **pulse [PI]:** Cyclic input
* **readStabilizerSendThrust [RI]:** [socketClient](#socketClient)
* **takeoff [RI]:** [cClient](#cClient)

### PixyProcess

This block converts the data from camera to position information which can be used as feedback to drone control loop.  

* **getPosition [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **processData[PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### socketClient

This block is deigned to integrate feedback, controller and trajectory generator together to calculate the control commands. After that, the control commands is transmitted to Python code running outside via "socketClient" block.   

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