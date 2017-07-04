The technical documentation reflects the design decisions made during the development of FlyingTasters. Two different approaches were followed, a top-down and a bottom-up approach, both aiming to have similar results and contributing to each other during the development phase. Integration between them is still an ongoing task.

## Terminology

In order to prevent confusion about certain terms, you can check the [**Glossary**](Glossary) with the most used terms in the FlyingTasters project. Also, find the list of the most relevant [**Acronyms**](acronyms).

## System Architecture
We decompose the prototype into software and hardware aspects. In the architecture diagrams, we specify what the prototype is made of in terms of functional blocks, what is the precise interface of each block, and in what implementation language or modeling tool the function shall be developed. [Read more.](System-Architecture)

## Technical challenges

* [Drone communication](drone-communication)
* [Positioning system](#positioning-system)
* [Trajectory generation](#trajectory-generation)
* [Trajectory Tracking controller](#trajectory-tracking-controller)
* [Safety measures](#safety-measures)
* [Drone firmware](#drone-firmware)
* [Working with data-types](#working-with-data-types)

### Drone communication

The Crazyflie firmware supports multiple drone communication with one radio dongle. The first step of the communication is to set each drone to have a unique URI link. Using the default address that was set it was possible to send commands and also receive log data from multiple drones. The addresses in this radio chip are a bit like MAC addresses, they discriminate packets on the same channel. [Read more.](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Drone-Communication)

### Positioning system

A positioning system using a [Z-Ranger](https://www.bitcraze.io/z-ranger-deck/) and a [Pixy CMU cam 5](http://www.cmucam.org/projects/cmucam5) was selected among other [possible positioning systems](Choosing-a-positioning-system). This presented two main challenges: communicating with the camera from the TASTE environment and getting the position information.

#### Communication with the Pixy camera
Pixy has three separate methods of communication:
* Serial: this includes SPI, I2C and UART interfaces. The serial interfaces all use a simplified protocol with a small code and memory footprint. The code is simple to port to different microcontrollers. This is the method that is used for communication with Arduino. Using the serial protocol, Pixy sends complete information about what it detects, and it accepts simple commands for setting the pan/tilt servos, etc.
* USB: the USB interface is intended for microcontrollers that have more memory resources (RAM and flash). The code for the USB protocol has a larger memory footprint. This is the method that is used to talk to the Raspberry Pi and BeagleBone Black, and it is used by PixyMon to stream live video and read/write configuration information.
* Analog/digital: this is the simplest interface and doesn't even have a protocol.   

Since our prototype is based on Linux, we chose USB as an interface to talk to Pixy camera. The [libpixyusb](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Setup-guide) provides a software application programming interface (API) for communicating with Pixy over USB. [Read more.](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Camera-communication)  

#### Position detection

In order to obtain the coordinates of the drones, we use both the Z-ranger and the Pixy camera. The Z-ranger gives height information that the built-in firmware of the Crazyflies can understand and act upon it. However, the remaining two spatial coordinates are more complex to obtain. Since there is no built-in solution for that task, we implemented our own [solution](Position-detection) using the Pixy camera.

### Trajectory generation

The basic idea of the trajectory generation is to provide the reference points to the controller from predefined data points every loop. Additionally, by counting the running time, the moment to update the next point can be controlled.
The block diagram below describes the concept of algorithm inside the block. 

![The concept of trajectory generator](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/trajactory.png)
* The example of generating trajectory for single drone can be found in [Taste socket control4](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Taste-socket-control4)
* The example of generation trajectory for three drones can be found in [Taste socket control final](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Taste-socket-control-final)

###  Trajectory Tracking controller

With six degrees of freedom (three rotational and three translational) and only four independent control inputs
(four motor speeds), crazyflie is an under-actuated system.Thus in order to utilize the 6 degrees of freedom completely, the rotation and translation motion of the quadrotor are coupled. Basically, there are 4 variables (x, y, z, yaw) that needs to be controlled in order to track the trajectory that is generated by trajectory generator. x, y , yaw controller were implemented as cascaded control system that part of them are employed in ground station and the rest of the loop are on-board.![Simulink Model of Crzyflie controllers](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/simulink-model.JPG)

####  Yaw and altitude controller

During planar maneuver, it is necessaty to keep height and yaw of crazyflie at certain value. for feedback control, hight and yaw data are available by using crazyflie z-ranger sensor and IMU data. As it is shown in the figure, PID is implemented on-board as altitude controller that send the coorosponding thrust required to maintain the height of the drone. Thus, desired altitude of drone is sent as an input to the altitude controller from ground. The same strategy is also applied for yaw controller from ground station that generate the reference input for  on-booard rate controller as an yaw rate. The yaw controller are designed as cascaded controller that produces the required torque as an input to control mixer. The output of control mixer is the motors PWM of the crazyflie.  

#### X-Y Position controller
Translational movement in x,y direction are coupled with pitch and roll movemment of the crazyflie.In order to control
the position of a quadrotor, its attitude need to be controlled. Hence, the control
law is broken down into two parts, namely, the feedback attitude control loop (inner
loop) and the feedback position control loop (outer loop) as it is shown in the figure.

![Position control x-y block diagram](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/position%20control.png)
Onboard attitude controller consists of two loops as a cascaded controller. The outer loop performs at 250Hz that generates the desired roll and pitch rate for rate controller. position. The attitude controller uses the pitch
and roll angles estimates from the sensor fusion algorithm, compares them to the external
commands and feeds them to the rate controller.The goal of this controller running at 500Hz is to calculate the input variation from the equilibrium point of the motors in order to create the angular momentum required for the state variables
p, q and r. 
The ground controller is responsible to feeds the attitude controller with the desired roll and pitch value to move in y, x direction in body coordinate system, respectively. Therefore, the error in x,y global coordinate system needs to be transformed into crazyflie coordinate system as a function of Euler angles. The position controller is designed based on linearized dynamics of the crazyflie in x,y-direction using pole placement. The poles of the closed loop system are placed at (-2,-3) for both x, y controllers. The corresponding variable gains are then calculated for state feedback control. The results of simulation and experiments demonstrated the efficacy of the controller in providing fast and robust performance. 

### Safety measures

description on how the Safety measures were designed, 
* references to the prototypes that use it
* reference to the related architecture elements
* maybe a diagram of the desired output (visual explanation of the algorithm)

### Drone firmware

In electronic systems and computing, firmware is a type of software that provides control, monitoring and data manipulation of engineered products and systems. Typical examples of devices containing firmware are embedded systems, computers, and mobile phones. The firmware contained in these devices provides the low-level control program for the device. Bitcraze crazyflie comes with its own firmware, Crazyflie 2.0. [Read more.](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Drone-firmware)