<p style="text-align: center;">

**Integrated architecture** is the result of the fusion of the [SysArch_SharedWM](SysArch_SharedWM) prototype and the [Final prototype](Taste-socket-control-final). The main modification are: the absence of cyclic interfaces and the use of additional functions to interface with Simulink functions.

During testing on the native Debian machine, we encountered problems with cyclic interfaces. When we removed these interfaces from the supervisors, some interfaces needed to be switched. For instance, instead of the System Supervisor asking for world data at each clock cycle, this data is now provided whenever it is available. 

Another problem was implementing the controller in Simulink. When a function is written in Simulink, there can only be one interface towards this block. To overcome this problem, we added an extra block to pass the control data from the control block towards Houston. 

Next, we faced a problem with the Mission Sensor (MS) Supervisor towards the MS Communication block. Since this last block uses an infinite loop to retrieve data, the MS Supervisor was not able to switch states ones this function is called. Therefore we added an extra block to be called by the MS Supervisor. This block would then call the MS Communication. In this way, the new block would be stuck in the infinite loop while the MS Supervisor was able to fulfill his task correctly. 

The datatypes and functions in this architecture are set up to handle multiple drones. The architecture was tested on the drone. We were able to receive data and send control inputs. However, there were some timing issues between receiving and sending data. We received data at approximately 50 Hz while we could only send inputs once every couple of seconds. We saw lift off, but the control was not stable. We think this could have something to do with the communication between the supervisors.

## Interface view
![SysArch_sharedWM](https://github.com/FlyingTasters2017/FlyingTasters/blob/development/images/SA_implemented.PNG)

## Main functions

### [AS_Supervisor](#interface-view)

AS_Supervisor serves the same function described in the [SysArch](SysArch) and the [SysArch_SharedWM](SysArch_SharedWM) prototypes.

* **put_raw_ASD [PI]:** Used for taking incoming data from the drone.
* **talk_with_ASSV [PI]:** Used for changing the state of the AS_Supervisor to either waiting or running.
* **store_ASD [RI]:** [World_Model](#world_model)
* **process_ASD [RI]:** [ASD_Processing](#asd_processing)

### [ASD_Processing](#interface-view)

ASD_Processing serves the same function described in the [SysArch](SysArch) and the [SysArch_SharedWM](SysArch_SharedWM) prototypes.

* **process_ASD [PI]:** Takes care of normalizing the data provided by the **Socket_Client**.

### [Control_Data_Storage](#interface-view)

Control_Data_Storage serves as a communication interface that provides the drone commands to the **Houston** function

* **calc_control [RI]:** [Drone_Control](#drone_control)
* **calculate_control_input [PI]:** Receives the data needed to produce a command. This command is requested from the **Drone_Control** function and forwarded to **Houston** through the interface **put_control_data**.
* **put_control_data [RI]:** [Houston](#houston)

### [Drone_Control](#interface-view)

Drone_Control serves a similar function to the one described in the [SysArch](SysArch) and the [SysArch_SharedWM](SysArch_SharedWM) prototypes. However, in this prototype, this function has an implementation similar to the  **controller** functions described in the [taste-socket-control4](taste-socket-control4)  and [Taste-socket-control-final] (Taste-socket-control-final) prototypes. Because of its Simulink implementation, which forces the use of a singular interface, the function [Control_Data_Storage](#control_data_storage) was added to the system.

* **calc_control [PI]:** Takes care of producing drone commands out of the Error calculated by the **Trajectory_Generator**. It would store its value until requested.

### [Enable_Pass](#interface-view)

Enable_Pass is an auxiliary function used to trigger the "camera data" gathering process within the **MS_Communication**. It was necessary to separate this functionality from the **MS_Supervisor** because the infinite loop that receives the "camera data" would block the MS_Supervisor and it wouldn't complete its tasks.

* **enable_pixycam [PI]:** This interface allows the **MS_Supervisor** to delegate the start of the **MS_Communication**.
* **enable_pixycam_pass [RI]:** [MS_communication](#ms_communication)

### [GUI](#interface-view)

GUI serves the same function described in the [SysArch](SysArch) and the [SysArch_SharedWM](SysArch_SharedWM) prototypes.

* **set_user_input [RI]:** [System_Supervisor](#system_supervisor)
* **update_GUI [PI]:** This function updates the **GUI** with the values obtained from the ¨dummy data¨. This function is used by the **System_Supervisor**.

### [Houston](#interface-view)

Houston serves a similar function to the one described in the [SysArch](SysArch) and the [SysArch_SharedWM](SysArch_SharedWM) prototypes. The difference is that in this prototype, due to the lack of cyclic interfaces, the command sending process is not triggered by a "clock" but from the **Control_Data_Storage**, which notifies when a command is ready to be sent.

* **talk_with_Houston [PI]:** Used for changing the state of the AS_Supervisor to either waiting or running.
* **put_control_data [PI]:** Receives the command from the **Control_Data_Storage**, and forwards it to the **send_control_data** interface.
* **send_control_data [RI]:** [Socket_Client](#socket_client)
* **store_control_data [RI]:** [World_Model](#world_model)
* **comm_clock [PI]:** Determines the internal command sending cycle.

### [Mission_Safety](#interface-view)

Mission_Safety serves the same function described in the [SysArch](SysArch) and the [SysArch_SharedWM](SysArch_SharedWM) prototypes.

* **check_mission_safety [PI]:** Returns safety events information out of the **world data** provided by the **System_Supervisor**.

### [MS_communication](#interface-view)

MS_communication serves a similar function to the one described in the [SysArch](SysArch) and the [SysArch_SharedWM](SysArch_SharedWM) prototypes. However, in this prototype we discarded the use of cyclic interfaces, and as a result we implemented the "camera data" obtaining process in a infinite loop which sends "camera data" when ready to the **MS_Supervisor**. This function appears also in the [taste socket control4](taste-socket-control4) and [Taste socket control final](Taste-socket-control-final) prototypes as the function **PixyCam**.

* **enable_pixycam_pass [PI]:** This interface triggers the infinite loop that is responsible of the "camera data" obtaining process.
* **put_raw_MSD [RI]:** [MS_Supervisor](#ms_supervisor)

### [MS_Supervisor](#interface-view)

MS_Supervisor serves a similar function to the one described in the [SysArch](SysArch) and the [SysArch_SharedWM](SysArch_SharedWM) prototypes. It handles the incoming data from the camera into the system. In this prototype, data is stored into the **World_Model** for later use. In this prototype it also starts the "camera data" obtaining process from the **MS_Communication** function through the auxiliary function **Enable_Pass**.

* **enable_pixycam [RI]:** [Enable_Pass](#enable_pass)
* **put_raw_MSD [PI]:** Used for taking incoming data from the camera.
* **store_MSD [RI]:** [MSD_Storage](#msd_storage)
* **talk_with_MSSV [PI]:** Used for changing the state of the MS_Supervisor to either waiting or running.
* **process_MSD [RI]:** [MSD_Processing](#msd_processing)

### [MSD_Processing](#interface-view)

MSD_Processing serves the same function described in the [SysArch](SysArch) and the [SysArch_SharedWM](SysArch_SharedWM) prototypes.

* **process_MSD [PI]:** Takes care of normalizing the data provided by the **MS_communication**.

### [Socket_Client](#interface-view)

Socket_Client serves the same function described in the [SysArch_SharedWM](SysArch_SharedWM) prototype.

* **send_control_data [PI]:** This interface, together with **put_raw_ASD**, works in the same way as the interface **readStabilizerSendThrust** appearing in the **Socket_Client** of the [taste socket control4](taste-socket-control4) and [Taste socket control final](Taste-socket-control-final) prototypes.
* **put_raw_ASD [RI]:** [AS_Supervisor](#as_supervisor)

### [System_Supervisor](#interface-view)

System_Supervisor serves a similar function to the one described in the [SysArch](SysArch) and the [SysArch_SharedWM](SysArch_SharedWM) prototypes. It handles the process of generating new commands for the drone out of the information obtained from both the drone and the camera. In this prototype, it takes the necessary **world data** using the interface **update_world_data** from the **World_Model**. This data serves on determining the "safety events" and the desired trajectory for the drone. Finally, it instructs the **Drone_Control** to generate a command.

* **check_mission_safety [RI]:** [Mission_Safety](#mission_safety).
* **talk_with_Houston [RI]** [Houston](#houston)
* **talk_with_ASSV [RI]:** [AS_Supervisor](#as_supervisor)
* **talk_with_MSSV [RI]:** [MS_Supervisor](#ms_supervisor)
* **calculate_control_input [RI]** [Control_Data_Storage](#control_data_storage)
* **choose_trajectory [RI]** [Trajectory_Generator](#trajectory_generator)
* **update_world_data [RI]:** [World_Model](#world_model)
* **update_GUI [RI]:** [GUI](#gui)
* **set_user_input [PI]:** Used for changing the state of the AS_Supervisor to either waiting or running.

### [Trajectory_Generator](#interface-view)

Trajectory_Generator serves the same function described in the [SysArch](SysArch) and the [SysArch_SharedWM](SysArch_SharedWM) prototypes.

* **choose_trajectory [PI]:** Takes care of producing Error information out of the **world data** and the **safety events** provided by the **System_Supervisor**.

### [World_Model](#interface-view)

World_Model serves the same function described in the [SysArch](SysArch) and the [SysArch_SharedWM](SysArch_SharedWM) prototypes.

* **store_MSD [PI]:** Used for taking processed agent data from the **AS_Supervisor**.
* **store_ASD [PI]:** Used for taking processed camera data from the **MS_Supervisor**.
* **store_control_data [PI]:** Used for taking the commands sent to the drone from the **Houston**.
* **update_world_data [PI]:** Takes care of producing **world data** out of the stored drone and camera data previously provided by the **System_Supervisor**.


</p>