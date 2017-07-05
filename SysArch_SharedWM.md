**SysArch_SharedWM** is an evolution on the [SysArch](SysArch) prototype. One of the main changes is the fusion of the **ASD_Storage** and **MSD_Storage** into a unified **World_Model**, this was done in order to reduce load on the **System_Supervisor**. Another modification is the addition of responsibilities to the **Houston**, this is due to the inclusion of the **Socket_Client** which is the new interface between the System and the drone.

## Interface view
![SysArch_sharedWM](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/SA_sharedWM.PNG)

## Main functions

### [AS_Supervisor](#interface-view)

AS_Supervisor serves a similar function to the one described in the [SysArch](SysArch) prototype. The difference is that the interface **put_raw_asd** is triggered by the **Socket_Client** function this time. This data is processed through the interface **process_ASD** and then stored into the **World_Model** for later use.

* **put_raw_ASD [PI]:** Used for taking incoming data from the drone.
* **talk_with_ASSV [PI]:** Used for changing the state of the AS_Supervisor to either waiting or running.
* **store_ASD [RI]:** [World_Model](#world_model)
* **process_ASD [RI]:** [ASD_Processing](#asd_processing)

### [ASD_Processing](#interface-view)

ASD_Processing serves the same function described in the [SysArch](SysArch) prototype.

* **process_ASD [PI]:** Takes care of normalizing the data provided by the **Socket_Client**.

### [Camera_Dummy](#interface-view)

Camera_Dummy serves the same function described in the [SysArch](SysArch) prototype. It emulates the assumed behavior of a camera. 

* **put_camera_data [RI]:** [MS_communication](#ms_communication)
* **cam_clock [PI]:** Determines the internal data generation cycle.

### [Drone_Control](#interface-view)

Drone_Control serves a similar function to the one described in the [SysArch](SysArch) prototype. The difference is that it generates commands when instructed by the **System_Supervisor** but instead of returning them, it stores them until the **Houston** asks for them using the interface **get_control_data**. This was decided so that the **System_supervisor** could finish its process faster.

* **get_control_data [PI]:** Returns the last calculated drone command.
* **calculate_control_input [PI]:** Takes care of producing drone commands out of the Error calculated by the **Trajectory_Generator**. It would store its value until requested.

### [Drone_Dummy](#interface-view)

Drone_Dummy serves the same function described in the [SysArch](SysArch) prototype. It emulates the assumed behavior of a drone.

* **talk_with_drone [PI]:** Used to simulate the reception of commands/control data by the drone.

### [GUI](#interface-view)

GUI serves the same function described in the [SysArch](SysArch) prototype.

* **set_user_input [RI]:** [System_Supervisor](#system_supervisor)
* **update_GUI [PI]:** This function updates the **GUI** with the values obtained from the ¨dummy data¨. This function is used by the **System_Supervisor**.

### [Houston](#interface-view)

Houston serves a similar function to the one described in the [SysArch](SysArch) prototype. The difference is: when in the running state, Houston is triggered by the interface **comm_clock** which makes it  obtain the latest command produced and available from the **Drone_Control**. This command is later sent to the drone through the **Socket_Client** and also to the **World_Model** through the interface **store_control_data**.

* **talk_with_Houston [PI]:** Used for changing the state of the AS_Supervisor to either waiting or running.
* **get_control_data [RI]:** [Drone_Control](#drone_control)
* **send_control_data [RI]:** [Socket_Client](#socket_client)
* **store_control_data [RI]:** [World_Model](#world_model)
* **comm_clock [PI]:** Determines the internal command sending cycle.

### [Mission_Safety](#interface-view)

Mission_Safety serves the same function described in the [SysArch](SysArch) prototype.

* **check_mission_safety [PI]:** Returns safety events information out of the **world data** provided by the **System_Supervisor**.

### [MS_communication](#interface-view)

MS_communication serves the same function described in the [SysArch](SysArch) prototype.

* **put_camera_data [PI]:** This function is used by the **Camera_Dummy** as recipient of incoming drone data. This data is forwarded through the interface **put_raw_MSD **.
* **put_raw_MSD [RI]:** [MS_Supervisor](#ms_supervisor)

### [MS_Supervisor](#interface-view)

MS_Supervisor serves a similar function to the one described in the [SysArch](SysArch) prototype. It handles the incoming data from the camera into the system. In this prototype, data is stored into the **World_Model** for later use.

* **put_raw_MSD [PI]:** Used for taking incoming data from the camera.
* **store_MSD [RI]:** [MSD_Storage](#msd_storage)
* **talk_with_MSSV [PI]:** Used for changing the state of the MS_Supervisor to either waiting or running.
* **process_MSD [RI]:** [MSD_Processing](#msd_processing)

### [MSD_Processing](#interface-view)

MSD_Processing serves the same function described in the [SysArch](SysArch) prototype.

* **process_MSD [PI]:** Takes care of normalizing the data provided by the **MS_communication**.

### [Socket_Client](#interface-view)

Socket_Client serves as a communication bridge with the drones from within the TASTE environment. This client connects to the [Python Socket Server](Python-Socket-Server) and is able to send commands to the drones and receive the data information from their sensors. This function is also used, but with different functionality, in the [taste socket control4](taste-socket-control4) and [Taste socket control final](Taste-socket-control-final) prototypes.

* **send_control_data [PI]:** This interface, together with **put_raw_ASD**, works in the same way as the interface **readStabilizerSendThrust** appearing in the **Socket_Client** of the [taste socket control4](taste-socket-control4) and [Taste socket control final](Taste-socket-control-final) prototypes.
* **put_raw_ASD [RI]:** [AS_Supervisor](#as_supervisor)
* **talk_with_drone [RI]:** [Drone_Dummy](#drone_dummy)

### [System_Supervisor](#interface-view)

System_Supervisor serves a similar function to the one described in the [SysArch](SysArch) prototype. It handles the process of generating new commands for the drone out of the information obtained from both the drone and the camera. In this prototype, it takes the necessary **world data** using the interface **update_world_data** from the **World_Model**. This data serves on determining the "safety events" and the desired trajectory for the drone. Finally, it instructs the **Drone_Control** to generate a command.

* **update_clock [PI]:** Determines the internal command generation cycle.
* **check_mission_safety [RI]:** [Mission_Safety](#mission_safety).
* **talk_with_Houston [RI]** Used for changing the state of the Houston to either waiting or running.
* **calculate_control_input [RI]** [Drone_Control](#drone_control)
* **choose_trajectory [RI]** [Trajectory_Generator](#trajectory_generator)
* **update_world_data [RI]:** [World_Model](#world_model)
* **update_GUI [RI]:** [GUI](#gui)
* **set_user_input [PI]:** Used for changing the state of the AS_Supervisor to either waiting or running.
* **talk_with_ASSV [RI]:** [AS_Supervisor](#as_supervisor)
* **talk_with_MSSV [RI]:** [MS_Supervisor](#ms_supervisor)

### [Trajectory_Generator](#interface-view)

Trajectory_Generator serves the same function described in the [SysArch](SysArch) prototype.

* **choose_trajectory [PI]:** Takes care of producing Error information out of the **world data** and the **safety events** provided by the **System_Supervisor**.

### [World_Model](#interface-view)

World_Model similar function to the one described in the [SysArch](SysArch) prototype. However, in this prototype, it serves as well as a combination of the **ASD_Storage** and **MSD_Storage** functions. 

* **store_MSD [PI]:** Used for taking processed agent data from the **AS_Supervisor**.
* **store_ASD [PI]:** Used for taking processed camera data from the **MS_Supervisor**.
* **store_control_data [PI]:** Used for taking the commands sent to the drone from the **Houston**.
* **update_world_data [PI]:** Takes care of producing **world data** out of the stored drone and camera data previously provided by the **System_Supervisor**.