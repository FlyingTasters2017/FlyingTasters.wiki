**SysArch_SharedWM** is an evolution on the [SysArch](SysArch) prototype. One of the main changes is the fusion of the **ASD_Storage** and **MSD_Storage** into a unified **World_Model**, this was done in order to reduce load on the **System_Supervisor**. Another modification is the addition of responsibilities to the **Houston**, this is due to the inclusion of the **Socket_Client** which is the new interface between the System and the drone.

## Interface view
![SysArch_sharedWM](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/SysArch_sharedWM.JPG)

## Main functions

### AS_Supervisor

AS_Supervisor serves a similar function to the one described in the [SysArch](SysArch) prototype. The difference being in the fact that the interface **put_raw_asd** is triggered by the **Socket_Client** function this time. This data is processed through the interface **process_ASD** and then stored into the **World_Model** for later use.

* **put_raw_ASD [PI]:** Used for taking incoming data from the drone.
* **talk_with_ASSV [PI]:** Used for changing the state of the AS_Supervisor to either waiting or running.
* **store_ASD [RI]:** [World_Model](#world_model)
* **process_ASD [RI]:** [ASD_Processing](#asd_processing)

### ASD_Processing

ASD_Processing serves the same function described in the [SysArch](SysArch) prototype.

* **process_ASD [PI]:** Takes care of normalizing the data provided by the **Socket_Client**.

### Camera_Dummy

Camera_Dummy serves the same function described in the [SysArch](SysArch) prototype. It emulates the assumed behavior of a camera. 

* **put_camera_data [RI]:** [MS_communication](#ms_communication)
* **cam_clock [PI]:** Determines the internal data generation cycle.

### Drone_Control

Drone_Control serves a similar function to the one described in the [SysArch](SysArch) prototype. The difference is that it generates commands when instructed by the **System_Supervisor** but instead of returning them, it stores them until the **Houston** asks for them using the interface **get_control_data**. This was decided so that the **System_supervisor** could finish its process faster.

* **get_control_data [PI]:** Returns the last calculated drone command.
* **calculate_control_input [PI]:** Takes care of producing drone commands out of the Error calculated by the **Trajectory_Generator**. It would store its value until requested.

### Drone_Dummy

Drone_Dummy serves the same function described in the [SysArch](SysArch) prototype. It emulates the assumed behavior of a drone.

* **talk_with_drone [PI]:** Used to simulate the reception of commands/control data by the drone.

### GUI

tbw

* **set_user_input [RI]:** [System_Supervisor](#system_supervisor)
* **update_GUI [PI]:** tbw

### Houston

Houston plays the role of an agent/drone communication centre. Its task is to work as an interface that allows the communication between the drone and the system.In this prototype, it can be in two different states: **waiting** or **running**. Waiting is a default state and in it won't perform any action. While running, Houston is triggered by the interface **comm_clock** which makes it to obtain the latest command produced and available from the **Drone_Control**. This command is later sent to the drone through the **Socket_Client** and also to the **World_Model** through the interface **store_control_data**.

* **talk_with_Houston [PI]:** Used for changing the state of the AS_Supervisor to either waiting or running.
* **get_control_data [RI]:** [Drone_Control](#drone_control)
* **send_control_data [RI]:** [Socket_Client](#socket_client)
* **store_control_data [RI]:** [World_Model](#world_model)
* **comm_clock [PI]:** Determines the internal command sending cycle.

### Mission_Safety

This function is where the safety events are calculated out of the **world data**.

* **check_mission_safety [PI]:** Takes care of producing safety events information out of the **world data** provided by the **System_Supervisor**.

### MS_communication

MS_communication works as an interface that allows the communication between the camera(mission sensors) and the system.

* **put_camera_data [PI]:** This function is used by the **Camera_Dummy** as recipient of incoming drone data. This data is forwarded through the interface **put_raw_MSD **.
* **put_raw_MSD [RI]:** [MS_Supervisor](#ms_supervisor)

### MS_Supervisor

MS_Supervisor fulfils the function of handling incoming data from the camera into the system. In this prototype, it can be in two different states: **waiting** or **running**. Waiting is a default state and in it won't perform any action. While running, MS_Supervisor is triggered by the interface **put_raw_MSD** which provides data from the camera. This data is processed through the interface **process_MSD** and stored into the **World_Model** for later use.

* **put_raw_MSD [PI]:** Used for taking incoming data from the camera.
* **store_MSD [RI]:** [MSD_Storage](#msd_storage)
* **talk_with_MSSV [PI]:** Used for changing the state of the MS_Supervisor to either waiting or running.
* **process_MSD [RI]:** [MSD_Processing](#msd_processing)

### MSD_Processing

This function is where the incoming camera (mission sensor) data is processed and normalised so later the system can produce better results.

* **process_MSD [PI]:** Takes care of normalising the data provided by the **MS_communication**.

### Socket_Client

tbw

* **send_control_data [PI]:** tbw
* **put_raw_ASD [RI]:** [AS_Supervisor](#as_supervisor)
* **talk_with_drone [RI]:** [Drone_Dummy](#drone_dummy)

### System_Supervisor

System_Supervisor handles the process of generating new commands for the drone out of the information obtained from both the drone and the camera. In this prototype, it can be in two different states: **waiting** or **running**. Waiting is a default state and in it won't perform any action. While running, System_Supervisor is triggered by the interface **update_clock** starting the command generation process. First, it takes the necessary data using the interfaces **get_ASD_storage** and **get_MSD_storage** and fuses them together inside the **World_Model** producing **world data**. Later this data serves on determining the "safety events" and the desired trajectory for the drone. Finally, a command would be produced by the **Drone_Control** and sent to the drone by the interface **control_agents##.

* **update_clock [PI]:** tbw
* **check_mission_safety [RI]:** [Mission_Safety](#Mission_Safety).
* **talk_with_Houston [RI]**
* **calculate_control_input [RI]**
* **choose_trajectory [RI]**
* **update_world_data [RI]:** [World_Model](#world_model)
* **update_GUI [RI]:** [GUI](#gui)
* **set_user_input [PI]:** Used for changing the state of the AS_Supervisor to either waiting or running.
* **talk_with_ASSV [RI]:** [AS_Supervisor](#AS_Supervisor)
* **talk_with_MSSV [RI]:** [MS_Supervisor](#MS_Supervisor)

### Trajectory_Generator

This function is where the Error is calculated out of the **world data** and the **safety events**.

* **choose_trajectory [PI]:** Takes care of producing Error information out of the **world data** and the **safety events** provided by the **System_Supervisor**.

### World_Model

This function is where the drone data and the camera data are fused, producing **world data**.

* **store_MSD [PI]:** Used for taking processed agent data from the **AS_Supervisor**.
* **store_ASD [PI]:** Used for taking processed camera data from the **MS_Supervisor**.
* **store_control_data [PI]:** Used for taking the commands sent to the drone from the **Houston**.
* **update_world_data [PI]:** Takes care of producing **world data** out of the stored drone and camera data previously provided by the **System_Supervisor**.