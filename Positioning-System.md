# Positioning System
The detecting of the position of each agent is compulsory for achieving the goal. In that sense, some literature survey has been accomplished and the results are summarized below.
## Solution Suggestion
After searches on the topic and discussions within the team, the following three sensors will be used together. The information received from the IMU will be used for sensor fusion on x,y,z dimensions, the x,y positioning will be obtained from Pixy CMU Cam 5 and height (z-axis)  information will be obtained from Laser sensor. 
**3 for each drone and 1 back up; totally 4 laser sensor + 1 Pixy CMU Cam 5, _total cost is 150 € in total._**
![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/Table1.PNG)

The limitations of this selection are as follows:
* The FOV area of the camera is limited and increases parallel to the height of the camera. But bigger the area causes less accuracy on the detection.
* The laser sensor gives height measurement until 2 m. This means drones can fly in a controlled manner until 2 m. 
* We will need a platform to mount Pixy Cam 5 onto the top of the demo/test field. 
* We need to communicate with Pixy Cmu Cam using USB or UART protocol. Embedding this communication into TASTE environment is a challenge.

## Discussion of other options
The following 3 suggestions from the ESA are evaluated below. The result of the evaluation can be summarized as:

* Open MV cam has similar properties to Pixy Cmucam 5. However, it provides less processed image than pixy cmucam and requires some software development work for object recognition. 
* The Raspberry Pi camera-module is a cheaper option than Pixy Cmucam 5, but it is not a standalone device. To be able to generate position information from this module, a Rasperry Pi computer is required. In that case the cost of the final assembly will be similar to Pixy Cmucam 5. Still, it has an important disadvantage, it will require programming work for image processing. 
* PX4 Optical Flow sensor should be implemented to each drone individually. Since, we will have three drones, then three of them is necessary and this increases cost. Also, the dimensions and weight of it are not suitable for CrazieFlie mini drones. The payload of the drone is less than 30 grams.

![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/Table2.PNG)

Other options are summarized below. UWBS system is very expensive and requires a lot of testing. Kinect system requires some image processing development. We do not want to develop image processing software because of the time restrictions. Even though we run the risk of image processing work, it is possible to find cheaper solutions. Then the following two options are also neglected. 

![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/table3.png)

There are much more and other advanced solutions for 3D position detection of the objects like. Some examples can be given as computer vision and mapping systems, laser scanning, radars etc.But these kinds of solutions are out of scope and are not applicable for the system because of their complexity and the cost.