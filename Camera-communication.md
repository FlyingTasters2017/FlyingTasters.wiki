Using the TASTE virtual machine with the following specification:  
>Distributor ID: 	Debian  
>Description:    	Debian GNU/Linux 9.0 (stretch)  
>Release:           	9.0  
>Codename:      		stretch,  


we were unable to connect properly to the PixyCam. Whenever we tried to reach PixyMon from this virtual machine; it could detect a connection but was unable to further complete the connection as shown in the figure below.  

![pixyMon_GUI](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/1_PixyMon%20GUI_message.png) 
 
Connecting via different virtual machines but that did not work either. We did not investigate this problem further. Since, we were able to work effectively using a native Linux installation, we migrated away from the virtual machine and set up taste on a native Debian Stretch installation.   

### Implementation  in TASTE  
You can see the ["PixyData"](https://github.com/FlyingTasters2017/FlyingTasters/wiki/Pixy-Data) small project as an example.

### References:  
http://cmucam.org/projects/cmucam5/wiki/ 

