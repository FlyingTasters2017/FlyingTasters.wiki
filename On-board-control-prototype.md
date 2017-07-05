This page describes the on board control prototype that we built using ADA [Certyflie](https://github.com/AdaCore/Certyflie) firmware. Furthermore, this page will describe how to continue development in this direction.

This prototype was intended to showcase the control on the Crazyflie board. Having the control on the drone itself will eliminate all the communication issues that we have in between the ground control and the drones. 

# Current structure and description of the functions

![external library](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/on_board_control_intr.PNG)

* ### Copter_IMU
This function reads the sensor data from the drones and provides input data for the control law. Additionally, this function process the output from the control law which is the power for each of the quadcopter's motors. The function is written using ADA language.

* ### Control_law
This function handles the control of the quadcopter. It is implemented using Simulink. This control law needs to take care of the behavior of the drone, controlling the roll, pitch, yaw, and calculating the thrust for each motor. 

Remark: This prototype needs further development. Currently, the prototype has problems with calculating the thrust for the motors. Simulink model that describes the control, currently is not working as expected. 

# How to debug the prototype
For debugging this prototype you need [J-Link](https://www.segger.com/products/debug-probes/j-link/) device. 

Steps to set up the debugger:
* Version to download: J-Link Software and documentation pack for Linux, DEB Installer, 32-bit (v6.16a)
* Open two terminal windows
* In the first window run this command
   * JLinkGDBServer -device STM32F405RG -if SWD
* In the second window run these commands:
   * arm-eabi-gdb binary/binaries/cortex_m_partition
   * tar extended-remote :2331
   * load binary/binaries/cortex_m_partition
   * monitor reset
   * c

To set a breakpoint in a file run this command:
* b filename:line 
Optionally if you want your breakpoints not to stop your program you need to run these commands:
* commands breakpoint_number
Then write several commands to set up the command:
* silent
* Optional: echo MyText
* Optional: p My_Variable_Name
* c
* end

Execute "c" when ready to continue your program

# Further development