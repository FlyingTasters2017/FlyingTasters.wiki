**SysArch** is a prototype developed as proof of concept of the **FlyingTasters** system architecture. The idea behind it was separation of concerns between three main processes that are expected to happen at the same time: data collection from the mission sensor (a camera), data collection from the agent (a drone) and the generation of new commands to send to the agent/drone.

The main objective of the prototype was to test how such concurrent tasks would interact. To achieve this, "dummy data" was used in all the involved interfaces.

## Interface view
![dummy2](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/SA_storages.PNG)

## Main functions

### [AS_Supervisor](#interface-view)

AS_Supervisor fulfils the function of handling incoming data from the agent/drone into the system. In this prototype, it can be in two different states: **waiting** or **running**. Waiting is a default state and in which it won't perform any action. While running, AS_Supervisor is triggered by the interface **put_raw_ASD** which provides data from the agent. This data is processed through the interface **process_ASD** and stored into the **ASD_Storage** for later use.

* **put_raw_ASD [PI]:** Used for taking incoming data from the drone.
* **talk_with_ASSV [PI]:** Used for changing the state of the AS_Supervisor to either waiting or running.
* **store_ASD [RI]:** [ASD_Storage](#ASD_Storage)
* **process_ASD [RI]:** [ASD_Processing](#ASD_Processing)

### [ASD_Processing](#interface-view)

This function is where the incoming agent/drone data is processed and normalized so later the system can produce better results.

* **process_ASD [PI]:** Takes care of normalizing the data provided by the **Socket_Client**.

### [ASD_Storage](#interface-view) 

ASD_Storage works as a storage where incoming data from the drone is kept until the **System_Supervisor** needs it.

* **get_ASD_storage [PI]:** Provides processed agent data to the **System_Supervisor**.
* **store_ASD [PI]:** Used for taking processed agent data from the **AS_Supervisor**.

### [Camera_Dummy](#interface-view) 

This function emulates the assumed behavior of a camera. It generates camera data at a specific rate determined by its internal clock. This flow of data triggers the refinement process where it is transformed into useful information for the system.

* **put_camera_data [RI]:** [MS_communication](#MS_communication)
* **cam_clock [PI]:** Determines the internal data generation cycle.

### [Drone_Control](#interface-view)

This function is where the drone commands are generated before being sent to the drone.

* **calculate_control_input [PI]:** Takes care of producing drone commands out of the Error calculated by the **Trajectory_Generator**.

### [Drone_Dummy](#interface-view)

This function emulates the assumed behavior of a drone. It generates drone data at a specific rate determined by its internal clock. This flow of data triggers the refinement process where it is transformed into useful information for the system.

* **drone_clock [PI]:** Determines the internal data generation cycle.
* **put_drone_data [RI]:** [Houston](#Houston)
* **send_control_data [PI]:** Used to simulate the reception of commands/control data by the drone.

### [GUI](#interface-view)

GUI is a function implemented using TASTE´s default ¨GUI¨ options. In this prototype it serves as a debugging tool. It can start the system as well. This is done by sending messages to the **System_Supervisor**.

* **set_user_input [RI]:** [System_Supervisor](#System_Supervisor)
* **update_GUI [PI]:** This function updates the **GUI** with the values obtained from the ¨dummy data¨. This function is used by the **System_Supervisor**.

### [Houston](#interface-view)

Houston plays the role of an agent/drone communication center. Its task is to work as an interface that allows the communication between the drone and the system.

* **put_drone_data [PI]:** This function is used by the **Drone_Dummy** as recipient of incoming drone data. This data is forwarded through the interface **put_raw_ASD**.
* **control_agents [PI]:** This function is used by the **System_Supervisor** as recipient of outgoing drone commands. This data is forwarded through the interface **send_control_data**.
* **put_raw_ASD [RI]:** [AS_Supervisor](#AS_Supervisor)
* **send_control_data [RI]:** [Drone_Dummy](#Drone_Dummy)

### [Mission_Safety](#interface-view)

This function is where the safety events are calculated out of the **world data**.

* **check_mission_safety [PI]:** Takes care of producing safety events information out of the **world data** provided by the **System_Supervisor**.

### [MS_communication](#interface-view)

MS_communication works as an interface that allows the communication between the camera(mission sensors) and the system.

* **put_camera_data [PI]:** This function is used by the **Camera_Dummy** as recipient of incoming drone data. This data is forwarded through the interface **put_raw_MSD **.
* **put_raw_MSD [RI]:** [MS_Supervisor](#MS_Supervisor)

### [MS_Supervisor](#interface-view)

MS_Supervisor fulfils the function of handling incoming data from the camera into the system. In this prototype, it can be in two different states: **waiting** or **running**. Waiting is a default state and in it won't perform any action. While running, MS_Supervisor is triggered by the interface **put_raw_MSD** which provides data from the camera. This data is processed through the interface **process_MSD** and stored into the **MSD_Storage** for later use.

* **put_raw_MSD [PI]:** Used for taking incoming data from the camera.
* **talk_with_MSSV [PI]:** Used for changing the state of the MS_Supervisor to either waiting or running.
* **store_MSD [RI]:** [MSD_Storage](#MSD_Storage)
* **process_MSD [RI]:** [MSD_Processing](#MSD_Processing)

### [MSD_Processing](#interface-view)

This function is where the incoming camera (mission sensor) data is processed and normalised so later the system can produce better results.

* **process_MSD [PI]:** Takes care of normalising the data provided by the **MS_communication**.

### [MSD_Storage](#interface-view)

MSD_Storage works as a storage where incoming data from the camera is kept until the **System_Supervisor** needs it.

* **get_MSD_storage [PI]:** Provides processed camera data to the **System_Supervisor**.
* **store_MSD [PI]:** Used for taking processed camera data from the **MS_Supervisor**.

### [System_Supervisor](#interface-view)

System_Supervisor handles the process of generating new commands for the drone out of the information obtained from both the drone and the camera. In this prototype, it can be in two different states: **waiting** or **running**. Waiting is a default state and in it won't perform any action. While running, System_Supervisor is triggered by the interface **clock** starting the command generation process. First, it takes the necessary data using the interfaces **get_ASD_storage** and **get_MSD_storage** and fuses them together inside the **World_Model** producing **world data**. Later this data serves on determining the "safety events" and the desired trajectory for the drone. Finally, a command would be produced by the **Drone_Control** and sent to the drone by the interface **control_agents##.

* **clock [PI]:** Determines the internal command generation cycle.
* **check_mission_safety [RI]:** [Mission_Safety](#Mission_Safety).
* **calculate_control_input [RI]:**
* **control_agents [RI]:** [Houston](#Houston).
* **choose_trajectory [RI]:**
* **get_ASD_storage [RI]:** [ASD_Storage](#ASD_Storage).
* **get_MSD_storage [RI]:** [MSD_Storage](#MSD_Storage).
* **process_world_data [RI]:** [World_Model](#World_Model).
* **set_user_input [PI]:** Used for changing the state of the AS_Supervisor to either waiting or running.
* **talk_with_ASSV [RI]:** [AS_Supervisor](#AS_Supervisor)
* **talk_with_MSSV [RI]:** [MS_Supervisor](#MS_Supervisor)
* **update_GUI [RI]:** [GUI](#GUI)

### [Trajectory_Generator](#interface-view)

This function is where the Error is calculated out of the **world data** and the **safety events**.

* **choose_trajectory [PI]:** Takes care of producing Error information out of the **world data** and the **safety events** provided by the **System_Supervisor**.

### [World_Model](#interface-view)

This function is where the drone data and the camera data are fused, producing **world data**.

* **check_mission_safety [PI]:** Takes care of producing **world data** out of the drone data and the camera data provided by the **System_Supervisor**.