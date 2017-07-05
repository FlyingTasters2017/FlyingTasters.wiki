This prototype demonstrates a formation flying scenario for up to 3 CrazyFlies. PixyCam is used as a positioning system for getting the x and y position of the crazyFlies. The crazyFlies are identified by the PixyCam with help of different colored markers placed on top of them. The different colors used for the markers are red, blue and green. The height information of the drone is obtained from the z Range laser sensor installed on each drone. The communication with crazyFlies is done via sockets. The socket server is implemented in Python [link]. The socket client is implemented in C inside the taste model. 


## Interface view

![Interface view](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/taste-socket-control-final.png)

## Main functions

### [PixyCam](#interface-view)
This function implements the PixyCam API in the TASTE model.


* **pulse [PI]:** This is a cyclic timer. This is used to intialize the PixyCam function. Inside this, the function fetches all the detections made by camera. These detections have a unique signature id which is the id set for the color of detection while training the camera. Also all the detections have a width and height value. Using these values for each detection, the area is calculated to find the detection with biggest area for a particular detection. In this manner, the false positives are eliminated. After this the socket client is called with the pixel location data of the biggest detections for each color. All this happens in a loop and the time for each loop is around 20 ms. Since this is the time in which the socket client communicates with the crazyFlies as well, the communication frequency of the overall system can be altered by changing the time taken by this loop. In this implementation, every third sample is used for controlling the drones thereby skipping two samples and setting the time for communication to around 60 ms or communication frequency to around 16 Hz.
 
* **readStabilizerSendThrust [RI]:** [socketClient](#socketclient)

### [socketClient](#interface-view)
This function is used to establish connection with the socket server implemented in Python [link].

* **readStabilizerSendThrust [PI]:** This function is a provided interface for the PixyCam function. It recieves the pixel position data for each drone. A connection with server is setup during initialization phase. This connection is used to read the sensor data for all the connected drones. The data is received in JSON format and is parsed inside this function. The sensor data includes the height information from the z Range laser sensor. With this height information, the pixel position data for each drone is converted into real world coordinates by the PixyProcess function. The real world positions for each drone are passed to the trajectoryGen function which returns the reference point for each drone. The reference information, current position and sensor data for each drone is used to call their respective position controller. The position controller for each drone returns the yawrate, roll, pitch and height ref values for each drone which are send by the socket client function to the server. These commands are then sent to each drone from the socket server via the usb radio dongle.
  
* **processData[RI]:** [PixyProcess](#pixyprocess)

* **controlAction [RI]:** [controller](#controller)
* **controlAction2 [RI]:** [controller2](#controller2)
* **controlAction3 [RI]:** [controller3](#controller3)
* **getPosition [RI]:** [PixyProcess](#pixyprocess)
* **getReference [RI]:** [trajectoryGen](#trajectorygen)




### [controller](#interface-view)
This function is implemented in Simulink.  This includes position and yawrate controller for the red marker drone.

* **controlAction [PI]:** This is a provided interface for the socket client function. It receives the reference setpoints, current position and sensor data for one drone. It calculates the roll, pitch, yawrate and height ref values. The yawrate controller is a p controller with gain of 0.5. The position controller is a PD controller with gains Kp = 15 and Kd = 18. This controller is called with the information from the red marker drone and returns the relevant outputs for the red drone.


### [controller2](#interface-view)
This function is implemented in Simulink.  This includes position and yawrate controller for the blue marker drone.

* **controlAction2 [PI]:** This is a provided interface for the socket client function. It receives the reference setpoints, current position and sensor data for one drone. It calculates the roll, pitch, yawrate and height ref values. The yawrate controller is a p controller with gain of 0.5. The position controller is a PD controller with gains Kp = 15 and Kd = 18. This controller is called with the information from the blue marker drone and returns the relevant outputs for the blue drone.

### [controller3](#interface-view)
This function is implemented in Simulink.  This includes position and yawrate controller for the green marker drone.

* **controlAction3 [PI]:** This is a provided interface for the socket client function. It receives the reference setpoints, current position and sensor data for one drone. It calculates the roll, pitch, yawrate and height ref values. The yawrate controller is a p controller with gain of 0.5. The position controller is a PD controller with gains Kp = 15 and Kd = 18. This controller is called with the information from the green marker drone and returns the relevant outputs for the green drone.


### [PixyProcess](#interface-view)
This function is converts the pixel position data for each drone to real world x and y coordinates. 

* **processData[PI]:** This is a provided interface for the socket client function. The inputs are sensor data and pixel position data for each drone. This fucntion converts the pixel position data into real world coordinates based on the current height of the drone and the height of the camera which is a constant and determined while setting up the camera in the test field area.





### [trajectoryGen](#interface-view)

The "trajactoryGen" block contains code programmed in C to generate the required trajectories of three drones for formation flying. 

* **getReference [PI]:** The "getReference" function calculates the reference points for three different drones based on either the current position of drones or time in every loop.  