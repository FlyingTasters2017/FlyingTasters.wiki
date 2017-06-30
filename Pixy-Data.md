Prototype for communicating with Pixy camera.
>Remarks: Make sure that you installed prerequisite libraries and linked with the libraries appropriately in TASTE. [Here](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Setup-guide#configuring-the-pixy-camera) is how to do it. 
## Interface View
![Interface View](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/pixy_IV.jpg)
## Main Functions
### PixyCam
* pulse [PI]  
Within this function we implement our code to talk to Pixy camera using [libpixyusb](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Setup-guide#configuring-the-pixy-camera). We receive **x, y** position with respect to pixel data in the current image, and **signature**, i.e. the identification number of the detected object.  

### PixyProcess  
* processdata [PI]  
In this interface we receive raw **x, y** position from the PixyCam. Then we convert the positions to the real world coordinate system. 