# Starting a formation flight mission

## Brief description

* The operator commands a drone formation to execute a mission. Actors: 1) drone formation (FlyingTasters); 2) Operator.

## Preconditions

* FlyingTasters system is powered up and doesn't have errors.
* There is an already predefined mission configuration file ready to be loaded into the system.
* Camera is on and detects drones.
* Drones are operative and on, they are also located on the ground describing the formation.

## Basic flow (mission is finite)

* Load mission configuration file.
* Formation lifts off and move to the specified height.
* Formation moves to the next position, using as contact reference the position of the anchor drone.
* Formation performs designated actions at the position.
* Go back to step 3 until the mission is over.
* Formation lands.

## Alternate flow (mission is infinite)

* 5-Go back to step 3.

## Exception flow (failure on-flight)

* 5b-System detects a problem within the formation.
* 6b-Formation lands.

## Exception flow (configuration error)

* 2b-System detects an error in configuration file.
* 3b-System awaits to be rebooted by the Operator.

## Post conditions

* System is ready to be reconfigured and awaits to execute new mission.
