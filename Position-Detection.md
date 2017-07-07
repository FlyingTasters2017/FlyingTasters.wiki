The Pixy camera has a built-in firmware with image processing capability in it. Thanks to this software this device can be tuned to detect color tags up to 7 different colors. The detailed information about the camera can be found [here.](http://cmucam.org/projects/cmucam5/wiki)
## Object Teaching and Configuring the Camera
The setting of the camera color detection parameters directly affects the performance of the position detection and resultant performance of the control system. Therefore, the tuning of the color detection parameters is crucial.

The camera has its own open source software called as PixyMon. These software is used for tuning the camera parameters. This process is called “training of the camera” or “teaching of the object to camera”. The values of the parameters are sensitive to background and light conditions and tuning should be confirmed via tests. Therefore it is a trial and error process. The detailed tutorial for the teaching of the camera is available online [here](http://cmucam.org/projects/cmucam5/wiki/Teach_Pixy_an_Object_2).

The focus of the camera can be adjusted by rotating the tip of the camera (focusing the camera affects the detection quality). 


## Coordinate System and Camera FOV

The camera is placed on top of the demo field and it works as a top camera to detect the color tags. The color tags are placed on top of the agents. To be able to have a correct world model, the definition of appropriate coordinate system is critical. To do this, the compatible orientation between the field of view (FOV) of the camera and the world coordinate system should be known. This definition is given in the following figure.

![Definition of the world coordinate axis with respect to the FOV of the camera](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/figure1.png)

In the figure, the FOV angle definitions of the camera is shown.The detected image by the camera is a rectangle with an aspect ratio of 16:10 and the resolution of the image (after image processing) is 320x200 pixels 
The projection of the geometric center of the image frame is assigned to be as the origin of the world coordinate system. The world coordinate defined in a way that the horizontal x-axis will be parallel to the wide side of the image frame, the positive direction of the z-axis is aligned with the height measurement of the agents, and the narrow side of the image is aligned parallel to the y-axis.


## Obtaining the Real World Coordinates

After the teaching of the objects to be detected, whenever an adequate size of blob is detected, the camera system recognizes it as a rectangle and send a data array. The format of this array is [id number, x, y, width, height]. The id number is the identification number of the defined colour, x and y are the position of the centre of the detected rectangle. 
The corresponding coordinate on the detected image frame is given in the following figure. Note that the origin of the frame coordinates is the top left corner of the image. Here, the unit is pixel. The central position of the detected blob is sent and it always provides positive numbers. Note that the image size is 320x200; therefore 0<x<320 and 0<y<200.
 
The origin of the world coordinate system is assigned to be as the centre of the image frame, therefore a transformation is required. If the distortions are assumed to be corrected in the camera firmware, then the transformation can be achieved using the following equation. Note that, the rotation of the agent is not taken into account, because the top camera always gives a rectangle independent from the orientation of the detected object. 

![Object recognition parameters and pixel measurements and transformation formula](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/figure2.png)

Following the obtaining the corresponding pixel coordinates of the detected object, the next step is the transformation of the pixel coordinate values to the real world dimensions.

![FOV of the camera, position of the agent, corresponding world coordinates and symbols](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/figure4.png)

In camera properties, the FOV angle of the camera is given as 47° for narrow side. Using this information and the schematic given in the figure above, the conversion factor between the real world distance and detected pixels can be obtained. In this figure, a and b shows the real distance in metres. Using trigonometry, since the height of the camera is fixed (h_cam), one can obtain the size of the corresponding real world distance, b as follows:

![formula](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/formula3.png)

Here, the real world distance b is obtained and it corresponds to 200 pixels, because the resolution of the image provided by the camera is 320x200. Since h_cam=1.8 m, corresponding conversion factor between per pixel to real distance is obtained and per pixel on the ground ppg=7.8 mm.
This means per detected pixel coordinate on the ground surface of the demo field corresponds to 7.8 mm distance in real world.

The agents will be above the ground and their height is known (measured by the laser sensor). Neglecting the distortions, the corresponding conversion factor from pixels to real world distance on the agent can be calculated using triangle similarity between the ground and agent levels.

![formula](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/figure5.png)

The multiplication of this coefficient with the previously obtained x_pix^new and y_pix^new values, yields the real world detected position of the objects.





