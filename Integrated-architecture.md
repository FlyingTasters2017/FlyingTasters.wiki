Explanation [issues](#issues)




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

## Issues

During testing on the native Debian machine, we encountered problems with cyclic interfaces. When we removed these interfaces from the supervisors, some interfaces needed to be switched. For instance, instead of the System Supervisor asking for world data at each clock cycle, this data is now provided whenever it is available. Another problem was implementing the controller in Simulink. When a function is written in Simulink, there can only be one interface towards this block. To overcome this problem, we added an extra block to pass the control data from the control block towards Houston. Next, we faced a problem with the Mission Sensor (MS) Supervisor towards the MS Communication block. Since this last block uses an infinite loop to retrieve data, the MS Supervisor was not able to switch states ones this function is called. Therefore we added an extra block to be called by the MS Supervisor. This block would then call the MS Communication. In this way, the new block would be stuck in the infinite loop while the MS Supervisor was able to fulfill his task correctly. The datatypes and functions in this architecture are set up to handle multiple drones. The architecture was tested on the drone. We were able to receive data and send control inputs. However, there were some timing issues between receiving and sending data. We received data at approximately 50 Hz while we could only send inputs once every couple of seconds. We saw lift off, but the control was not stable. We think this could have something to do with the communication between the supervisors.