# TERMS AND DEFINITIONS

## A
Accelerometer: A device that measures the acceleration forces in a certain direction. Accelerometers are vital for stabilization and navigation of aerial vehicles.

Autopilot: Automatic control for an aircraft, in our case, for the drones.

Actions: Actions to do in the locations of a trajectory.

Agent: Drone.

Agent high-level controller:  ?????

Agent Trajectory generator: In the scope of this project's architecture, the element that determines a trajectory for each drone based on its desired reference position and its current position.

Altitude: refers to how far the quad-copter is from ground level.

Attitude: It refers to the orientation and position of quad-copter. The way it is antenna are pointed on to earth, the way they spin in all the three axes. All quad-copter have attitude control devices to control their pitch, roll and yaw. They could be either small thrusters or momentum wheels whose spin produces counter spin to the satellite.

Auto mission: Within the scope of this project, a mission that has a predefined trajectory. The drone formation follows such trajectory without interacting with the user.

Autonomous Flight: Flight during which the aircraft has full control over the speed and the trajectory it follows.

## D
Drone: Any unmanned aerial vehicle.

Discrete world events: In the scope of this project, the different situations our system can recognize from analyzing the world data. These events affect the decisions our systems takes when controlling a formation during a mission.

Data storage: World model keeps track of history (for instance previous positions) 	

## E
Extensibility: We can add more functionalities or add different kinds of sensors or drones to it without too many changes to our design.

## F
Formation: A set of drones that form a shape and keep their relative distances.  In the scope of our architecture it can be understood as a collection of nodes and edges between nodes. Drones that will keep this formation are assigned to specific nodes.

Firmware - The sketch or software loaded into the microprocessor's memory.  The reason it is referred to as firmware is because it remains in non-volatile memory state even when power is removed.

## G
Ground communication center (Houston): In the scope of our design, the component that serves as an interface between the system's ground station and drones.

Ground station: Component of our system that takes care of the control of the mission.

## M	
Mission: The flight of a formation. It can follow a predefined trajectory or it can be controlled by a user.

Mission reference path: set of points in 3D space for a formation.

Mission sensors: The different sensors of the system.

Mission sensor data: Data obtained from mission sensors, this data is processed in order to obtain information about the environment the system is working on.

Mission Supervisor: State machine to keep track of the system state.

Mission safety: If you can estimate next positions maybe we could predict collision.

MSD communication center (Skynet): In the scope of our design, the component that serves as an interface between the system's ground station and the mission sensors.


## O	
Onboard: That are located on the board. In our case the PCB of the drone.

## P
Pitch: ????

Pilot mission: Pilot controls the formation and makes it fly around with a controller. No fixed trajectory.

Path: An input from the user. A series of locations in space that are followed by a drone or a formation in a specific order. A path also includes the series of actions per location. A drone or a formation can perform these actions in the specified locations

## Q	
Quadcopter: Has 4 rotors positioned on a horizontal plane like a helicopter. The varying speed of the rotors achieves both the direction of flight and the stability of the vehicle. 

Quadcopter UAV: Unmanned Aerial Vehicle

## R	
Reference height: ???

Reliable: That the system does what it is supposed to do when it is supposed to do it. In our case we want the system to maintain the formation at any time.

Roll - ????


Raw ASD: for example: Image 

Reference LLC input: Roll, pitch, yaw-rate, height /thrust (Φ,Θ,Ψ ̇,Vthrust)

## S 	
Sensor fusion: It can take several sensor measurement inputs of the same object and generates one estimation. For instance: Height can be estimated by combining information of pressure sensor, positioning system and integrating Z velocity.    

State estimator: if you know previous positions or velocities, you can estimate next positions.

Safety: A property that refers to not endangering something or someone.

Scalable: It refers to our system’s capability of increasing in size (by adding more sensors or more drones to it).

## T	
Trajectory:  Position and velocity for each agent in 4 degrees of freedom (DOF).
Thrust: Impulse. The vertical impulse that a drone’s propellers create.

## U	
User interrupt: User input that can be received at any time. It may be a command sent to control a formation or to make the system change state.

## W	
World data: Information stored within the world model.

World model: A bunch of data and information that serves as a reflection of the world. It is the way our system understand its environment.

## Y	
Yaw - The quadcopter rotation around it is center axis on a level plane. If you were looking down on a drone from above, yaw refers to the movement of the drone clockwise or counterclockwise.

# ABBREVIATIONS

4 degrees of freedom (DOF): x,y,z,ψ.

AADL Architecture Analysis and Design Language.

ASD Agent sensor data coming from agents used to do control.

ASD Automotive Systems Design.

ASN.1 Abstract Syntax Notation One.

ESA European Space Agency.

GCS Ground control station.

GUI Graphical user interface.

MSD Mission sensor data. 

MSD Mechatronic Systems Design.

OBSW Onboard Software.

PDEng Professional Doctorate in Engineering - the two-year post-Master's programs focusing on technological design at TU/e.

RTC Real Time Coordinates.

SDL Specification and Description Language (ITU-T).

ST Software technology.

SUAS Battery powered aircraft (quadcopter) which operates at a very low height and can be picked up by one person.

TU/e - Eindhoven University of Technology.