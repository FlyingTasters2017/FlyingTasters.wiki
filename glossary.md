TERMS AND DEFINITIONS

A
Accelerometer: A device that measures the acceleration forces in a certain direction. These devices are used to stabilize quadcopters, many times in windy conditions.
Autopilot: A capability of a drone to conduct a flight without real-time human control. For example, following pre-set GPS coordinates.
Actions: Actions to do in the locations of a trajectory.

Auto mission: There is a predefined trajectory and the formation follows it.

ASD: Agent sensor data coming from agents used to do control.

Agent: Drone.

Agent Trajectory generator: Determine trajectory for each drone based on desired reference position and current position.

Altitude: refers to how far the quadcopter is from ground level.

Attitude: It refers to the orientation and position of quadcopter. The way it is antenna are pointed on to earth, the way they spin in all the three axes. All quadcopter have attitude control devices to control their pitch, roll and yaw. They could be either small thrusters or momentum wheels whose spin produces counter spin to the satellite.
Autonomous Flight: When is managed by internal programming that have instructions on where to fly as guided by an onboard GPS system.
Agent high-level controller:  Altitude controller + Yaw controller + Path controller.
Input: X,Y,Z,Ψ
Output: Roll, pitch, yaw-rate, height/thrust (Φ,Θ,Ψ ̇,Vthrust) 

C
Continues world data: states of the objects inside the WM (current positions of drones).

D
Drone: Any unmanned aerial vehicle.
Discrete world events: Boolean flags for something happened (Collision flag).
Dotted line: Wireless connection.
Data storage: World model keeps track of history (for instance previous positions) 	
E
Extensibility: We can add more functionalities or add different kinds of sensors or drones to it without too many changes to our design.

F
Formation: (Drones that create a shape and keep their relative distances) A collection nodes and edges between nodes. Drones that will keep this formation will be assigned to specific nodes. 
Firmware - The sketch or software loaded into the microprocessor based products’ non-volatile memory.  The reason it is referred to as firmware is because it remains in non-volatile memory state even when power is removed.  Therefore, it is non-volatile.  In the autopilots case, it is an application (App for smart phone users) or program that determines how and what the auto pilot does.

G
Ground communication center (Houston): Interface between Ground station and drones.

M	
Mission: a specific formation that a drone or a formation needs to maintain while following a path. A mission without a specified path is a mission controlled by the pilot.
Movement: Following a straight line through the air from one position to another. While doing so, orientation of the drone can be static or changing.
Mission sensor data: Coming from external sensors used to get information from world.
Mission Supervisor: State machine to keep track of the system state.
Mission reference path: set of points in 3D space for a formation.
Mission safety: If you can estimate next positions maybe we could predict collision.
MSD communication center (Skynet): Interface between ground station and mission sensors.


O	
Onboard: That are located on the board. In our case the PCB of the drone.

P
Pitch: describes movement up and down along the vertical axis from the front to the back of the drone.
Pilot mission: Pilot controls the formation and makes it fly around with a controller. No fixed trajectory.
Trajectory:  Position and velocity for each agent in 4 degrees of freedom (DOF).

Path: An input from the user. A series of locations in space that are followed by a drone or a formation in a specific order. A path also includes the series of actions per location. A drone or a formation can perform these actions in the specified locations

Q	
Quadcopter: Has 4 rotors positioned on a horizontal plane like a helicopter. The varying speed of the rotors achieves both the direction of flight and the stability of the vehicle. 
Quadcopter UAV: Unmanned Aerial Vehicle

R	
Reference height: ??
Reliable: That the system does what it is supposed to do when it is supposed to do it. In our case we want the system to maintain the formation at any time.
Roll - The rotation of the aircraft from front to back on a copter. Basically it refers to the movement of the drone forward, backward, left and right along a horizontal axis.
RTC: Real Time Coordinates
Raw ASD: for example: Image 
Reference LLC input: Roll, pitch, yaw-rate, height /thrust (Φ,Θ,Ψ ̇,Vthrust)

S	
Sensor fusion: It can take several sensor measurement inputs of the same object and generates one estimation. For instance: Height can be estimated by combining information of pressure sensor, positioning system and integrating Z velocity.    
State estimator: if you know previous positions or velocities, you can estimate next positions.
Safety: A property that refers to not endangering something or someone.
Scalable: It refers to our system’s capability of increasing in size (by adding more sensors or more drones to it).

T	
Trajectory: A series of locations in space that are followed by a drone or a formation in a specific order. A trajectory also includes the series of actions per location. A drone or a formation can perform these actions in the specified location
Thrust: Impulse. The vertical impulse that a drone’s propellers create.

U	
User interrupt: User input that can be received at any time. It may be a command sent to control a formation or to make the system change state.

W	
World model: A bunch of data and information that serves as a reflection of the world. It is the way our system understand its environment.

Y	
Yaw - The quadcopter rotation around it is center axis on a level plane. If you were looking down on a drone from above, yaw refers to the movement of the drone clockwise or counterclockwise.






 
ABBREVIATIONS

4 degrees of freedom (DOF): x,y,z,ψ.
AADL Architecture Analysis and Design Language.
ASD Automotive Systems Design.
ASN.1 Abstract Syntax Notation One.
ESA European Space Agency.
GCS Ground control station.
GUI Graphic user interface.
MSD Mission sensor data. 
MSD Mechatronic Systems Design.
OBSW Onboard Software.
PDEng Professional Doctorate in Engineering - the two-year post-Master's programs focusing on technological design at TU/e.
RTC Real Time Coordinates.
SDL Specification and Description Language (ITU-T).
ST Software technology.
SUAS Battery powered aircraft (quadcopter) which operates at a very low height and can be picked up by one person.
TU/e - Eindhoven University of Technology.

