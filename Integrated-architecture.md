Prototype for communication using the socket-client v4 integrated with the PixyCam.


## Interface view
![SysArch_sharedWM](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/SA_implemented.PNG)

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

### Control_Data_Storage

tbw

* **calculate_control_input [PI]:** tbw
* **put_control_data [RI]:** [Houston](#houston)
* **calc_control [PI]:** [Drone_Control](#drone_control)

### Drone_Control

tbw

* **calc_control [PI]:** tbw

### Enable_Pass

tbw

* **enable_pixycam [PI]:** tbw
* **enable_pixycam_pass [RI]:** [MS_Communication](#ms_communication)

### GUI

tbw

* **set_user_input [RI]:** [System_Supervisor](#system_supervisor)
* **update_GUI [PI]:** tbw

### Houston

tbw

* **talk_with_Houston [PI]:** tbw
* **put_control_data [PI]:** [Control_Data_Storage](#control_data_storage)
* **send_control_data [RI]:** [Socket_Client](#socket_client)
* **store_control_data [RI]:** [World_Model](#world_model)

### MS_Communication

tbw

* **enable_pixycam_pass [PI]:** tbw
* **put_raw_MSD [RI]:** [MS_Supervisor](#ms_supervisor)

### Mission_Safety

tbw

* **check_mission_safety [PI]:** tbw

### MS_Supervisor

tbw

* **put_raw_MSD [PI]:** tbw
* **process_MSD [RI]:** [MSD_Processing](#msd_processing)
* **talk_with_MSSV [PI]:** tbw
* **store_MSD [RI]:** [MSD_Storage](#msd_storage)
* **enable_pixycam [RI]:** [Enable_Pass](#enable_pass)


### MSD_Processing

tbw

* **process_MSD [PI]:** tbw

### Socket_Client

tbw

* **send_control_data [PI]:** tbw
* **put_raw_ASD [RI]:** [AS_Supervisor](#as_supervisor)

### System_Supervisor

tbw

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