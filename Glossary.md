This is a reference glossary with the most relevant terms used in the FlyingTasters project.

| [A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) | [H](#h) | [I](#i) | [J](#j) | [K](#k) | [L](#l) | [M](#m) | [N](#n) | [O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) | [V](#v) | [W](#w) | [X](#x) | [Y](#y) | [Z](#z) |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |

## A
* Accelerometer: A device that measures the acceleration forces in a certain direction. Accelerometers are vital for stabilization and navigation of aerial vehicles.

* Autopilot: Automatic control for an aircraft, in our case, for the drones.

* Actions: Actions to do in the locations of a path.

* Agent: Each individual drone

* Agent high-level controller: Component of the architecture which transforms position information of the agent to reference LLC input that the Agent low-level controller can process.

* Agent low-level controller: Component of the architecture that is embedded in the agent, its function is to calculate thruster control signals from the reference LLC input. 

* Agent Trajectory generator: In the scope of this project's architecture, the element that determines a trajectory for each drone based on its desired reference position and its current position.

* Altitude: refers to how far the quad-copter is from ground level.

* Attitude: It refers to the orientation and position of quad-copter. The way it is antenna are pointed on to earth, the way they spin in all the three axes. All quad-copter have attitude control devices to control their pitch, roll and yaw.

* Auto mission: Within the scope of this project, a mission that has a predefined path. The drone formation follows such path without interacting with the user.

* Autonomous Flight: Flight during which the aircraft has full control over the speed and the path it follows.

## D
* Drone: Any unmanned aerial vehicle.

* Discrete world events: In the scope of this project, the different situations our system can recognize from analyzing the data contained in the world model. These events affect the decisions our systems takes when controlling a formation during a mission.

## E
* Extensibility: We can add more functionalities or add different kinds of sensors or drones to it without too many changes to our design.

## F
* Formation: A set of drones that form a shape and keep their relative distances.  In the scope of our architecture it can be understood as a collection of nodes and edges between nodes. Drones that will keep this formation are assigned to specific nodes.

Firmware - The sketch or software loaded into the microprocessor's memory.  The reason it is referred to as firmware is because it remains in non-volatile memory state even when power is removed.

## G
* Ground communication center (Houston): In the scope of our design, the component that serves as an interface between the system's ground station and drones.

* Ground station: Component of our system that takes care of the control of the mission.

## M	
* Mission: The flight of a formation. It can follow a predefined path or it can be controlled by a user.

* Mission reference path: set of points in 3D space for a formation.

* Mission sensors: The different sensors of the system.

* Mission sensor data: Data obtained from mission sensors, this data is processed in order to obtain information about the environment the system is working on.

* Mission Supervisor: State machine to keep track of the system state.

* Mission safety: ???

* MSD communication center (Skynet): In the scope of our design, the component that serves as an interface between the system's ground station and the mission sensors.

## O	
* Onboard: That are located on the board. In our case the PCB of the drone.

## P
* Path: An input from the user. A series of locations in space that are followed by a drone or a formation in a specific order. A path also includes the series of actions per location. A drone or a formation can perform these actions in the specified locations

* Pilot: A kind of users that can interact with the system and control the movement of a formation.

* Pitch: Motion around the side-to-side axis. A positive pitching motion raises the front of the aircraft and lowers the back.

* Pilot mission: Within the scope of this project, a mission that has no predefined path. A pilot controls the formation and makes it fly around with a controller.

## Q	
* Quad-copter: Has 4 rotors positioned on a horizontal plane like a helicopter. The varying speed of the rotors achieves both the direction of flight and the stability of the vehicle. Rotors are oriented in a vertical axis.

## R	
* Reference height: ???

* Reliable: That the system does what it is supposed to do when it is supposed to do it. In our case we want the system to maintain the formation at any time.

* Roll: Motion around the front-to-back axis. A positive rolling motion lifts the left side and lowers the right side.

* Raw ASD: Unprocessed data collected from the onboard sensors of the agent.

* Reference LLC input: A message sent to the agent that contains roll, pitch, yaw and thrust information.

## S 	
* Sensor fusion: It can take several sensor measurement inputs of the same object and generates one estimation. For instance: Height can be estimated by combining information of pressure sensor, positioning system and integrating Z velocity.    

* State estimator: if you know previous positions or velocities, you can estimate next positions.

* Safety: A property that refers to not endangering something or someone.

* Scalable: It refers to our system’s capability of increasing in size (by adding more sensors or more drones to it).

## T	
* Trajectory:  Position and velocity for each agent in 4 degrees of freedom (DOF).
* Thrust: Impulse. The vertical impulse that a drone’s propellers create.

## U	
* User interrupt: User input that can be received at any time. It may be a command sent to control a formation or to make the system change state.

## W	
* World model: A bunch of data and information that serves as a reflection of the world. It is the way our system understand its environment.

## Y	
* Yaw: Motion around the vertical axis. A positive yawing motion moves the front of the aircraft to the right.
