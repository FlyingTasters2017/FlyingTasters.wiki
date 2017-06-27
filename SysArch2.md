

## Interface view
![dummy2](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/dummy2.JPG)


## Main functions

### AS_Supervisor

tbw

* **put_raw_ASD [PI]:** tbw
* **talk_with_ASSV [PI]:** tbw
* **store_ASD [RI]:** [ASD_Storage](#ASD_Storage)
* **process_ASD [RI]:** [ASD_Processing](#ASD_Processing)

### ASD_Storage

tbw

* **get_ASD_storage [PI]:** tbw
* **store_ASD [PI]:** tbw

### Camera_Dummy

tbw

* **put_camera_data [RI]:** [MS_communication](#MS_communication)
* **cam_clock [PI]:** tbw

### Drone_Control

tbw

* **calculate_control_input [PI]:** tbw

### Drone_Dummy

tbw

* **drone_clock [PI]:** tbw
* **put_drone_data [RI]:** [Houston](#Houston)
* **send_control_data [PI]:** tbw

### GUI

tbw

* **set_user_input [RI]:** [System_Supervisor](#System_Supervisor)
* **update_GUI [PI]:** tbw

### Houston

tbw

* **put_drone_data [PI]:** tbw
* **control_agents [PI]:** tbw
* **put_raw_ASD [RI]:** [AS_Supervisor](#AS_Supervisor)
* **send_control_data [RI]:** [Drone_Dummy](#Drone_Dummy)

### Mission_Safety

tbw

* **check_mission_safety [PI]:** tbw

### MS_communication

tbw

* **put_camera_data [PI]:** tbw
* **put_raw_ASD [RI]:** [MS_Supervisor](#MS_Supervisor)

### MS_Supervisor

tbw

* **put_raw_MSD [PI]:** tbw
* **talk_with_MSSV [PI]:** tbw
* **store_MSD [RI]:** [MSD_Storage](#MSD_Storage)
* **process_MSD [RI]:** [MSD_Processing](#MSD_Processing)

### MSD_Storage

tbw

* **get_MSD_storage [PI]:** tbw
* **store_MSD [PI]:** tbw

### System_Supervisor

tbw

* **clock [PI]:** tbw
* **get_ASD_storage [RI]:** [ASD_Storage](#ASD_Storage)
* **get_MSD_storage [RI]:** [MSD_Storage](#MSD_Storage)
* **set_user_input [PI]:** tbw
* **update_GUI [RI]:** [GUI](#GUI)

### Trajectory_Generator

tbw

* **choose_trajectory [PI]:** tbw

### World_Model

tbw

* **check_mission_safety [PI]:** tbw