Prototype for communicating with Pixy camera.
>Remarks: Make sure that you installed prerequisite libraries and linked with the libraries appropriately in TASTE. [Here](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Setup-guide#Configuring-the-Pixy-camera) is how to do it. 
## Interface View
![Interface View](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/pixy_IV.jpg)
## Main Functions
### PixyCam
* pulse [PI] - cyclic interface  
Within this function we implement our code to talk to Pixy camera using [libpixyusb](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Setup-guide#Configuring-the-Pixy-camera)  
### PixyProcess  
* processdata [PI]