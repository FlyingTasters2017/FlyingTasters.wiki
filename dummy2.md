

## Interface view
![dummy2](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/dummy2.JPG)


## Main functions

### AS_Supervisor

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **put_raw_ASD [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **talk_with_ASSV [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **store_ASD [RI]:** [ASD_Storage](#ASD_Storage)
* **process_ASD [RI]:** [ASD_Processing](#ASD_Processing)

### ASD_Storage

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **get_ASD_storage [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **store_ASD [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### Camera_Dummy

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **put_camera_data [RI]:** [MS_communication](#MS_communication)
* **cam_clock [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### Drone_Control

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **calculate_control_input [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### Drone_Dummy

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **drone_clock [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **put_drone_data [RI]:** [Houston](#Houston)
* **send_control_data [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### GUI

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **set_user_input [RI]:** [System_Supervisor](#System_Supervisor)
* **update_GUI [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### Houston

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **put_drone_data [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **control_agents [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **put_raw_ASD [RI]:** [AS_Supervisor](#AS_Supervisor)
* **send_control_data [RI]:** [Drone_Dummy](#Drone_Dummy)

### Mission_Safety

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **check_mission_safety [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### MS_communication

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **put_camera_data [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **put_raw_ASD [RI]:** [MS_Supervisor](#MS_Supervisor)

### MS_Supervisor

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **put_raw_MSD [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **talk_with_MSSV [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **store_MSD [RI]:** [MSD_Storage](#MSD_Storage)
* **process_MSD [RI]:** [MSD_Processing](#MSD_Processing)

### MSD_Storage

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **get_MSD_storage [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **store_MSD [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### System_Supervisor

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **clock [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **get_ASD_storage [RI]:** [ASD_Storage](#ASD_Storage)
* **get_MSD_storage [RI]:** [MSD_Storage](#MSD_Storage)
* **set_user_input [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **update_GUI [RI]:** [GUI](#GUI)

### Trajectory_Generator

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **choose_trajectory [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### World_Model

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **check_mission_safety [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla