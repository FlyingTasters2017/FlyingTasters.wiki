Prototype for communication using the socket-client v4 integrated with the PixyCam.

## Interface view
![SysArch_sharedWM](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/SysArch_sharedWM.JPG)

## Main functions

### AS_Supervisor

tbw

* **put_raw_ASD [PI]:** tbw
* **talk_with_ASSV [PI]:** tbw
* **store_ASD [RI]:** [World_Model](#world_model)
* **process_ASD [RI]:** [ASD_Processing](#asd_processing)

### ASD_Processing
tbw

* **process_ASD [PI]:** tbw

### Camera_Dummy

tbw

* **put_camera_data [RI]:** [MS_communication](#ms_communication)
* **cam_clock [PI]:** tbw

### Drone_Control

tbw

* **get_control_data [PI]:** tbw
* **calculate_control_input [PI]:** tbw

### Drone_Dummy

tbw

* **talk_with_drone [PI]:** tbw

### GUI

tbw

* **set_user_input [RI]:** [System_Supervisor](#system_supervisor)
* **update_GUI [PI]:** tbw

### Houston

tbw

* **talk_with_Houston [PI]:** tbw
* **get_control_data [RI]:** [Drone_Control](#drone_control)
* **send_control_data [RI]:** [Socket_Client](#socket_client)
* **store_control_data [RI]:** [World_Model](#world_model)
* **comm_clock [PI]:** tbw

### MS_communication

tbw

* **put_camera_data [PI]:** tbw
* **put_raw_MSD [RI]:** [MS_Supervisor](#ms_supervisor)

### Mission_Safety

tbw

* **check_mission_safety [PI]:** tbw

### MS_Supervisor

tbw

* **put_raw_MSD [PI]:** tbw
* **store_MSD [RI]:** [MSD_Storage](#msd_storage)

### MSD_Processing

tbw

* **process_MSD [PI]:** tbw

### Socket_Client

tbw

* **send_control_data [PI]:** tbw
* **put_raw_ASD [RI]:** [AS_Supervisor](#as_supervisor)
* **talk_with_drone [RI]:** [Drone_Dummy](#drone_dummy)

### System_Supervisor

tbw

* **clock [PI]:** tbw
* **get_ASD_storage [RI]:** [ASD_Storage](#asd_storage)
* **get_MSD_storage [RI]:** [MSD_Storage](#msd_storage)
* **set_user_input [PI]:** tbw
* **update_GUI [RI]:** [GUI](#gui)

### Trajectory_Generator

tbw

* **choose_trajectory [PI]:** tbw

### World_Model

tbw

* **store_MSD [PI]:** tbw
* **store_ASD [PI]:** tbw
* **store_control_data [PI]:** tbw
* **update_world_data [PI]:** tbw