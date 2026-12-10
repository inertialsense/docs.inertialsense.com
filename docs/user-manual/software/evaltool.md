# EvalTool

## Overview

The EvalTool (Evaluation Tool) is a desktop GUI application for exploring and testing the functionality of Inertial Sense products in real time. It has scrolling plots, a 3D model view, table views of all data, a data logger, and a firmware update interface. The EvalTool can simultaneously interface with multiple Inertial Sense devices.

<center>
<iframe width="800" height="450" src="https://www.youtube.com/embed/31Sv49VBa9Q" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

</center>

## Download and Install

The EvalTool Windows desktop app installer (.exe) can be downloaded from the [Inertial Sense releases](https://github.com/inertialsense/InertialSenseSDK/releases) page.

## Getting Started

![EvalTool Serial Ports tab](images/evaltool_settings_ports_tab.png)

1. Connect the INS to your computer as described in the hardware section of this manual for your model.
1. Open the **Settings** > **Serial Ports** tab.
1. Click the **Find All** button, or open the port to your device by checking the **Open** checkbox.
1. The status box in the **Port** column and the **Link** status bar turn green while data is received from the device.
1. When using a serial interface such as RS-232, select the serial port baud rate in the **Baud Rate** drop-down menu.

### Data Logging Steps

To log data from your INS:

1. Connect your device to the EvalTool and open the port.
2. Go to the **Data Logs** tab.
3. Enable the data that you would like collected in the **Data Streams** area:
   1. Select one of the **RMC Preset** menu options. This enables the standard messages commonly used for logging. **PPD** (post-process data) is the recommended default.
   2. Enable any of the **DID** messages listed below by checking the **On** checkbox and setting the **Period Mult**.

4. Configure and enable logging in the **Data Log** area:
   1. The **Open Folder** button opens the log folder in a file explorer window.
   2. The **Format** drop-down menu selects the log file format (.raw, .dat, .csv, .kml).
   3. Press **Log** to start recording a new log.

5. The data being recorded is shown in the **Log Summary** sub-tab.
6. When you are finished, press **Disable**. The data is saved in the folder opened by **Open Folder**.

## Info Bar

The Info Bar is visible from every tab and shows basic connection information for the selected unit.

![EvalTool info bar](images/evaltool_info_bar.jpg)

1. **Link Status**: packets transmitted and received. Counts to 99, then resets to 0.
2. **Error Message**: error messages for the selected unit, from lost data packets to system resets.
3. **RTK Base Messages**: increments as the rover receives RTK messages from the base station. This is the main indicator that RTK messages are arriving.
4. **Currently selected unit**: the serial number of the unit whose live data is shown on each EvalTool tab.

## Update Firmware

![EvalTool firmware update](images/evaltool_firmware_update.png)

1. Go to the **Settings** > **Serial Port** tab.
1. Open the ports of the units to update. If a port does not open, you may need to change the baud rate.
1. Click **Update Firmware**.
1. Select the update type in the drop-down menu:

   | Update Type    | Description                                                  |
   | -------------- | ------------------------------------------------------------ |
   | FwPkg (.fpkg)  | Batch firmware update of multiple devices in one process. The .fpkg file contains multiple firmware files and instructions for sequencing the firmware updates of all available devices. **Note:** IMX-5 firmware update is not yet supported. |
   | GPX-1 (.bin)   | GPX-1 firmware update.                                       |
   | IMX-5 (.hex)   | (Legacy mode) IMX-5 firmware update using the legacy Inertial Sense bootloader (ISB). |

1. Select the firmware file by clicking the ellipsis (three dots) button next to the file name and opening the file.
1. For the IMX-5 update type, you can optionally select the bootloader .bin file. The bootloader is updated only if the selected file is newer than the bootloader on the connected unit.
1. Click **Start**.
1. Wait for the progress to reach 100% and click **Done**.

!!! note
    The firmware can only be updated at the following baud rates: 3000000, 921600, 460800, 230400, 115200.

## Tab Descriptions

### INS Tab

![EvalTool INS tab](images/evaltool_ins_tab.png)

1. **Attitude plot and table**: roll, pitch, and yaw of the selected unit. Hover the cursor over the radio buttons for more descriptions.
1. **Velocity plot and table**: U, V, W velocities.
1. **LLA plot and table**: latitude, longitude, and altitude.
1. **Simulation**: real-time, simulated image of the INS orientation.
1. **GPS summary**: GPS signal strength and accuracy.
1. **Mag Recal button**: calibrates the magnetometer about a single axis (for heavy, ground-based vehicles) or multiple axes.
1. **BIT (built-in test) button**: runs the built-in test on the unit.
1. **Link messages**: performance information on connected units and error messages.

### Sensors Tab

![EvalTool Sensors tab](images/evaltool_sensor_tab.png)

1. **Gyros plot and table**: gyro data of the selected unit, including standard deviation.
1. **Accelerometers plot and table**: accelerometer data of the selected unit, including standard deviation.
1. **Magnetometers plot and table**: magnetometer data of the selected unit, including standard deviation.
1. **Barometer plot and table**: barometric pressure, temperature, and humidity of the selected unit, including standard deviation.

### GPS Tab

![EvalTool GPS tab](images/evaltool_gps_tab.png)

1. **GPS CNO signal strength**: bar graph of each satellite used in the solution and its signal strength (CNO) in dB-Hz.
1. **Position accuracy plot and table**: RTK mode and status, including the number of satellites used in the RTK solution (max and mean).
1. **Satellites used table**: the GNSS ID of each satellite seen by the unit, with its tracking details.

### Map Tab

![EvalTool Map tab](images/evaltool_map_tab.png)

1. **Track Active**: keeps all units in the view.
1. **Zoom to Fit**: zooms the view to fit all units.
1. **Manual**: the view is moved manually.
1. **Location of units**: GPS location of each unit, showing the RTK, GPS (u-blox), and INS solutions.

### Data Sets Tab

![EvalTool Data Sets tab](images/evaltool_datasets_tab.png)

1. **List of DIDs (data identifiers)**: the data sets available for viewing. See [Data Set (DID) Descriptions](../com-protocol/DID-descriptions.md) for descriptions of the DIDs.
1. **List of variables in the DID**: the fields of the selected DID, updated in real time.

### Data Logs

![EvalTool Data Logs tab](images/evaltool_datalogs_tab.png)

#### Data Streams

This area enables streaming of DIDs.

1. **RMC Presets button**: enables a group of data sets. PPD (post-process data) is the preferred preset for post-processing and debug analysis.
2. **Save Persistent button**: saves the currently enabled data streams so they start automatically after a system restart. To clear persistent streams, stop streaming and then click **Save Persistent**.
3. **Stop Streaming**: stops all data streams. Streams saved as persistent start again at startup.

#### Data Log

1. **Enable/Disable button**: starts or stops a log of all streaming data, saved to a sub-folder named with the current timestamp in the "Logs" folder.
2. **Open Folder button**: opens the "Logs" folder where logs are saved.
3. **Format drop-down**: selects the log file type: .raw, .dat, .csv, or .kml.

   | Log Format             | Description                                                  |
   | ---------------------- | ------------------------------------------------------------ |
   | Raw packet (.raw)      | Binary file containing the data received over the serial ports, byte for byte. All packets remain in their native form. Used for logging Inertial Sense binary (ISB), NMEA, RTCM3, u-blox UBX binary, SPARTN, and any other packet format. ***Recommended for logging all data formats and for post-processing.*** |
   | Serial binary (.dat)   | Binary file containing Inertial Sense binary (ISB) DID data sets in "chunk" groups, in the order they appear on the serial port. Default file format. ***Recommended for post-processing.*** |
   | Comma separated (.csv) | Plain text file of tabular data, with fields separated by commas and each record on a new line. Easy to import into programs that handle tabular data, such as databases and spreadsheets. |

4. **Summary window**: the log folder path, the elapsed logging time, the total log size, and the DIDs being recorded with their dt (time between measurements).
5. **File conversion utility**: converts the data logs in a specified folder to another file type (e.g., .dat to .csv).

### Settings Tab

The Settings tab has three sub-tabs.

#### Serial Ports

![EvalTool Serial Ports tab](images/evaltool_settings_ports_tab.png)

1. **Open All**: opens all of the ports shown.
2. **Close All**: closes all of the ports shown.
3. **Find Devices**: finds the Inertial Sense units connected to the computer, opens their ports, and closes the others.
4. **Baud Rate**: the serial data rate.
5. **Update Firmware**: updates the unit firmware.
6. **Port Status**: a list of all connected COM ports with basic information for each. Checking the checkbox opens the port.

#### General

![EvalTool General tab](images/evaltool_settings_general_tab.png)

1. **Software Reset**: resets the unit, either all units on open COM ports or only the selected unit.
2. **Zero Motion**: informs the EKF that the system is stationary, which aids IMU bias estimation and can reduce drift in the INS attitude.
3. **DID_FLASH_CONFIG**: enables or disables features also available in the Data Sets tab. For more information about the flash configuration, see [Data Sets](../com-protocol/DID-descriptions.md#data-sets-dids).

#### GPS

![EvalTool GPS settings tab](images/evaltool_settings_gps_tab.png)

1. **IMX Parameters**: flash configuration settings commonly used when setting up RTK units.
1. **Status**: information relevant to RTK operation.
1. **Rover/Base Mode**: sets up RTK rovers and RTK base stations.
1. **Message Window**: confirmation messages and flash configuration writes.

### About Tab

The About tab shows version information for the EvalTool and the connected device, with links to the online documentation and software release information.

![EvalTool About tab](images/evaltool_about_tab.png)
