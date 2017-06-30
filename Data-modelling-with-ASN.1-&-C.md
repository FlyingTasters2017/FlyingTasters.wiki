We describe the system logical architecture and interfaces with ASN.1. The ASN.1 compiler will generate a semantically equivalent representation of this data type in the implementation language chosen by the user. To see TASTE datatypes we defined, go [here](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/ArchitectTeam/integration1_noClocks/DataView.asn)

### 1. Data Modelling with ASN.1
To give a simple example, the following ASN.1 construct can be written to specify a message received from a sensor for the position of an agent. 

![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/Position.png)

The structure above indicates that the ``Position” has dimensions are named ``x", ``y", and ``z". Once a structure has been defined, it can be used any place as a data type can be used. Let’s consider a structure Agent defined below. To create it we use:

![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/Agent.png)

### 2. Implementing data types in C
When functional modeling is completed, the modeling tools' code generators are invoked, and C code is generated. Modeling tools generate code in different ways, however – and even though the data structures of the generated code across different modeling tools are carrying semantically equivalent information, the actual code generated cannot interoperate as is:
![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/structinC.png)

A functional block in TASTE can be implemented with a code to access data types. The contents of a variable of any data type may be directly manipulated. Here is how such structure may be received as a parameter, edited, and then passed to a function.

`````void myFunction(const asn1SccAgent *IN_agent_data, asn1SccAgent *OUT_proccessed_agent_data){  
(*OUT_proccessed_agent_data).currentPosition.x = (*IN_agent_data).currentPosition.x + 10;
}
`````

### 3. Possible challenge
You could face a challenge when you want more than one record of the structure type, you have to create an array of structure like that:

![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/MultiAgent.png)

Suppose, you needed to figure out how to assign the value to dimensions of the position for each drone in C function. You can find some header files which are created automatically in the binary.c/auto-src folder after the first built of the code generation.


![](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/VM.png)
 
From these files, you can see the ways to access the data types which are declared in ANS.1 during the C implementation. According to this experiment, you could assign values to the array of the agents like that:

`````void myFunction(const asn1SccMultipleAgents *IN_multipleAgents_data, asn1SccMultipleAgents *OUT_proccessed_multipleAgents_data){  
(*OUT_proccessed_multipleAgents_data).agents.arr[0].currentPosition.x = (*IN_multipleAgents_data)..agents.arr[0].currentPosition.x + 10;
}
`````

