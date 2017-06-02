# Positioning System
The detecting of the position of each agent is compulsory for achieving the goal. In that sense, some literature survey has been accomplished and the results are summarized below.
## Solution Suggestion
After searches and discussions, the following three sensors will be used together. The information gotten from the IMU will be used for sensor fusion for x,y,z dimensions. The x,y positioning will be obtained from Pixy CMU Cam 5 and height (z axis)  information will be obtained from Laser sensor. 
**3 for each drone and 1 back up; totally 4 laser sensor + 1 Pixy CMU Cam 5, _total cost is 150 € in total._**
![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/table1.png)

The limitations of this selection are as follows:

* •	When the Pixy CMU Cam 5 is mounted onto a standard ceiling (about 2.8 m) ,the area on the ground corresponds to 2.4x3.9 in metres. 
* •	The laser sensor gives height measurement until 2 m. This means drones can fly in a controlled manner until 2 m. 
* •	We will need a platform to mount Pixy Cam 5 onto the top of the demo/test field. 
* •	We need to communicate with Pixy Cmu Cam using USB or UART protocol. Embedding this communication into TASTE environment is a challenge.

## Discussion of other options
The following 3 suggestions from the ESA are evaluated below. The result of the evaluation can be summarized as:

* •	Open MV cam has a similar properties to Pixy Cmucam 5. However it provides less processed image than pixy cmucam and requires some software development work for object recognition. 
* •	The Raspberry Pi camera-module looks like a very cheap option but it is not a standalone device. We will need a Rasperry Pi computer for it, then the cost will be very near to Pixy Cmucam 5 and still it requires programming work for image processing. 
* •	PX4 Optical Flow sensor should be implemented to each drone individually. This increases cost. Also the dimensions and weight of it are not suitable for CrazieFlie mini drones. The payload of the drone is less than 30 grams

![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/table2.png)

Other options are summarized below.  UWBS system is very expensive and requires a lot of testing. Kinect system requires some image processing development. We do not want to develop image processing software because of the time restrictions. Even though regarding image processing work, it is possible to find cheaper solutions. Then these two options are neglected. 

![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/table3.png)

There are a lot of more advanced solutions for 3D position detection of the objects like computer vision and mapping systems, laser scanning, radars etc, But these kind of solutions are out of scope and are not applicable for the system both for their complexity and the cost.