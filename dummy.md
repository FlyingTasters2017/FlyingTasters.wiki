Initial architecture design that aims to solve the 

## Interface view
![dummy](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/dummy.JPG)

## Main functions

### AS_Supervisor

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **put_raw_ASD [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **store_ASD [RI]:** [ASD_Storage](#ASD_Storage)

### ASD_Storage

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **get_ASD_storage [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **store_ASD [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### Camera_Dummy

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **put_camera_data [RI]:** [MS_communication](#MS_communication)
* **cam_clock [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### Drone_Dummy

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **put_drone_data [RI]:** [Houston](#Houston)
* **drone_clock [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### GUI

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **set_user_input [RI]:** [System_Supervisor](#System_Supervisor)
* **update_GUI [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

### Houston

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **put_drone_data [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **put_raw_ASD [RI]:** [AS_Supervisor](#AS_Supervisor)

### MS_communication

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **put_camera_data [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **put_raw_ASD [RI]:** [MS_Supervisor](#MS_Supervisor)

### MS_Supervisor

blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla

* **put_raw_MSD [PI]:** blablablablablablablablablablablablablablablablablablablablablablablablablablablablablabla
* **store_MSD [RI]:** [MSD_Storage](#MSD_Storage)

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