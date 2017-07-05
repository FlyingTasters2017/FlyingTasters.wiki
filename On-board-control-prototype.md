This page describes the on board control prototype that we built using ADA [Certyflie](https://github.com/AdaCore/Certyflie) firmware. Furthermore, this page will describe how to continue development in this direction.

This prototype was intended to showcase the control on the Crazyflie board. Having the control on the drone itself will eliminate all the communication issues that we have between the ground control and the drones. 

# Current structure and description of the functions

![external library](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/on_board_control_intr.PNG)

* ### Copter_IMU
This function reads the sensor data from the drones and provides input data for the control law. Additionally, this function process the output from the control law which is the power for each of the quadcopter's motors. The function is written using ADA language.

* ### Control_law
This function handles the control of the quadcopter. It is implemented using Simulink. This control law needs to take care of the behavior of the drone, controlling the roll, pitch, yaw, and calculating the thrust for each motor. 

Remark: This prototype needs further development. 

# How to debug the prototype

# Further development