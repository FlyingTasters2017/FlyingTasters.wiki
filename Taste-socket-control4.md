Prototype for communication using the socket-client v4 integrated with the PixyCam.

## Interface view
![Interface view](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/taste-socket-control4.JPG)

## Main functions

### [cClient](#interface-view)

The "cClient" block initialize necessary parameters which could be used by other blocks. 

* **takeoff [PI]:** This provided interface is regarded as a function which can be called by main block to initialize parameters 

### [controller](#interface-view)

The controller block is designed to calculate proper input command to drones based on the sensor information. 

* **controlAction [PI]:** This provided interface is the function that processed desired position data and current positions data. In every loop, this function send control command out to make the current positions of drones reach to the desired positions.

### [Pixycam](#interface-view)
This block contains the main process of system. Inside this block, different functions are called in certain order and combined together in while loop. The functions inside are introduced as below.

* **printTime [RI]:** This is a function to print out the real time of system.
* **processData[RI]:** This function is used to process the pixel data from camera so that the position of drone can be calculated.
* **pulse [PI]:** Cyclic input
* **readStabilizerSendThrust [RI]:** In this function, the trajectory generator, position feedback and controller are combined as a closed loop system. 
* **takeoff [RI]:** [cClient](#cClient)

### [PixyProcess](#interface-view)

This block converts the data from camera to position information which can be used as feedback to drone control loop.  

* **getPosition [PI]:** This function is called by socketclient block to get the processed drone position information.
* **processData[PI]:** This function is called by Pixycam block to process the raw camera data. 

### [socketClient](#interface-view)

This block is deigned to integrate feedback, controller and trajectory generator together to calculate the control commands. After that, the control commands is transmitted to Python code running outside via "socketClient" block.   

* **controlAction [RI]:** This function calculates the control inputs based on the feedbacks and references. 
* **getPosition [RI]:** This is the same as getPosition [PI]
* **getReference [RI]:** [trajectoryGen](#trajectoryGen)
* **readStabilizerSendThrust [PI]:** This is the same as readStabilizerSendThrust [RI].

It has a similar functions to other prototypes of socketClient: [A](link-to-A), [B](link-to-B).

### [Timer](#interface-view)

Timer is the block to print out the real time in operating system. 

* **printTime [PI]:** This is the same as printTime [RI].
### [trajectoryGen](#interface-view)

TrajectoryGen block calculates the points to make drones flying in predefined formation. 

* **getReference [PI]:** [trajectoryGen](#trajectoryGen)