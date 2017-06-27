# TASTE experience

TASTE is the integration tool that we used to connect different parts of the project written in different languages. Additionally we used it to verify our design, test our prototypes and simulate drone behavior. Moreover, the system logical and physical architecture is modeled using this tool.


## 1.  How did we use the tool 

First, we used TASTE to define the interfaces and the data that was exchanged between different parts of the system. The definition of the exchanging messages was really easy using ASN.1. 

Second, we generated the code skeletons, where we added the additional code processing the inputs and outputs.  

Next step was describing the deployment of the system using taste deployment view. 

The final step was verifying the system and testing it with Crazyflie. 

During the process of prototyping we were building and adjusting the system architecture. Most of the components of the system were written in different languages i.e. Simulink, C, SDL, Python, and ADA. This tool was extremely useful while integrating all these different parts. 

## 2.  Pros and Cons / Issues that we faced 

One issue that we faced was related with editing the data view. When your TASTE project is created and in the middle of the project you need to change or add something in the data view, you need first to make sure that you delete the binary folder (from previous build), otherwise the changes won't be loaded???

Complicated installation on native machine?????

Deployment view: When we had more than one node in the deployment view, the partition names were same in default. Default name is "x86_partition". It caused unsuccessful build. When we changed partition names as unique ones, project was able to to be built. ??? 

Unresponsive change of a function in C language: Let's assume that we have a function in C that has some interfaces. First time when we go to code edit mode (By pressing the button "Edit C source code" in the context menu of the function"), declarations of the functions are automatically generated. But from the second time, changes of the interfaces are not seen in the C code. In this case we add our changes manually. ???

## 3. Suggestions