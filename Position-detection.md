The Pixy camera has a built-in firmware with image processing capability in it. Thanks to this software this device can be tuned to detect color tags up to 7 different colors. 

The setting of the camera color detection parameters, directly affects the performance of the position detection and resultant performance of the control system. Therefore, the tuning of the color detection parameters is crucial.

The camera has its own open source software called as PixyMon. These software is used for tuning the camera parameters. This process is called “training of the camera” or “teaching of the object to camera”. The values of the parameters are sensitive to background and light conditions and tuning should be confirmed via tests. Therefore it is a trial and error process. 

The focus of the camera can be adjusted by rotating the tip of the camera (focusing the camera affects the detection quality). 


**TODO** Intro to subject

## COORDINATE SYSTEM DEFINITION AND THE FIELD OF VIEW OF CAMERA

The camera is placed on top of the demo field and it works as a top camera to detect the color tags. The color tags are placed on top of the agents. To be able to have a correct world model, the definition of appropriate coordinate system is critical. To do this, the compatible orientation between the field of view (FOV) of the camera and the world coordinate system should be known.

**TODO** Picture

The detected image by the camera is a rectangle with an aspect ratio of 16:10 and the resolution of the image (after image processing) is 320x200 pixels 
The projection of the geometric center of the image frame is assigned to be as the origin of the world coordinate system. The world coordinate defined in a way that the horizontal x-axis will be parallel to the wide side of the image frame, the positive direction of the z-axis is aligned with the height measurement of the agents, and the narrow side of the image is aligned parallel to the y-axis.




**TODO** Intro to subject




