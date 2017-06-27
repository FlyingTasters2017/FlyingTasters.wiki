**Default Crazyflie 2.0**  
The Crazyflie 2.0 is an open source project, with source code and hardware design both documented and available. All  development tools are open source (except for iOS). Aside from the firmware and software projects, there are a number of community supported APIs written in Java, Ruby, C/C++, C# and Javascript.
Crazyflie comes with the default firmware installed. The firmware can also be found [online](https://github.com/bitcraze/crazyflie-firmware), or in [BitcrazeVM](https://wiki.bitcraze.io/projects:virtualmachine:index) under /projects/crazyflie-firmware folder.

More about the default firmware can be found on [bitcraze site](https://www.bitcraze.io/crazyflie-2/).

During this project Python API was investigated and tried for communicating with the drone. Under /examples folder, multiple examples can be found. A good starting point is ramp.py example. It is a simple program that scans for available drones and connects to one, if one is found. Then it sends a simple command to the drone to set its thrust, pitch, roll and yaw rate;  
`commander.send_setpoint(roll, pitch, yawrate, thrust)`  
It can be easily tested and modified, but keep in mind that it’s not going to work as expected. Making it hover, for example, is not as easy as just sending a thrust command with standard value. Minimum thrust value for the drone to take off is approx. 33000. Another good example to get you going is basiclog.py. The structure of it is similar to ramp.py, but it's purpose is to log data that are received from the Stabilizer of the drone.

**AdaCore / Certyflie Firmware**  

The firmware is written in Ada 2012 and in SPARK 2014 and targets a STM32F4 chip, based on ARM. Therefore, a compiler for ARM (ELF) is needed: The "GNAT GPL 2016" compiler for ARM (ELF) is one such compiler. A recent GNAT Pro compiler for that target will also suffice. It implements the control law that’s missing from the original firmware that comes with the Crazyflie 2.0. Information on how to build or flash the firmware can be found on the link.

Certyflie Firmware is not the official BitCraze Firmware. However, it provides control law and a lot of functionalities. For example, one can send thrust value to a motor calling the procedure  
  `procedure Motor_Set_Power (ID : Motor_ID; Power : T_Uint16)`  
that is provided. During this project, this firmware was not exhaustively tested for its correctness and reliability.

AdaCore Certyflie firmware can be found [here](https://github.com/AdaCore/Certyflie), along with instructions on how to build it or flash it.
