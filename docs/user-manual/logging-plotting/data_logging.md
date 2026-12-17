# Logging

The SDK logging interface is defined in [SDK/src/ISLogger.h](https://github.com/inertialsense/InertialSenseSDK/blob/main/src/ISLogger.h). Data logs can be converted between file formats using the Inertial Sense data logger. The Inertial Sense software described below uses this logging interface.

## Logging with Inertial Sense Software

### [EvalTool](../software/evaltool.md)

1. Go to the **Data Logs** tab in the EvalTool.
1. Select the file type from the **Format** drop-down menu.
1. Select the data to record in the Data Streams section of the **Data Logs** tab:
    1. **Manual Selection**: select the data sets to stream and their update rates using the checkboxes and period multiples in the Manual Selection table.
    1. **INS**: log INS output (attitude, velocity, position) at 100 Hz by selecting **INS** from the RMC Presets drop-down.
    1. [**Post Process**](#post-process-data-ppd-logging-instructions): log IMU, GPS, INS, and other messages for post-processing and troubleshooting by selecting **PPD** from the RMC Presets drop-down.
1. Press **Enable** to start logging data.
1. Press **Disable** to stop logging data.
1. The **Open Folder** button opens the data log folder in File Explorer, e.g., `C:\Users\[username]\Documents\Inertial_Sense\logs`.
1. To change the root log folder, edit `Documents/Inertial Sense/settings.json` and add or change the logger key `"Directory": "FOLDER_FOR_LOGS"`.

### [CLTool](../software/cltool.md)

The CLTool is a command-line application, provided in the SDK, that can record post-process data. The `-h` option displays the CLTool help menu. See the [CLTool page](../software/cltool.md) for more information.

## Post Process Data (PPD) Logging Instructions

Post-process data (PPD) logs include both the input to and the output from the navigation filter. They are used to analyze, troubleshoot, and improve system performance. PPD logs can be recorded using the EvalTool, CLTool, or SDK.

### PPD RMC Bits Preset

A PPD log is created by setting the RMC bits to `RMC_PRESET_IMX_PPD` to enable PPD data streaming, and logging the stream to a binary (`.raw` or `.dat`) file. `RMC_PRESET_IMX_PPD` is defined in [data_sets.h](https://github.com/inertialsense/InertialSenseSDK/blob/main/src/data_sets.h).

### Logging PPD in EvalTool

To record post-process data in the EvalTool:

1. Go to the **Data Logs** tab in the EvalTool.
2. Press the **Data Log: PPD Log** button to start logging.
3. Toggle the **Data Log: Disable** button to stop logging.
4. The **Open Folder** button opens the folder where the data logs are stored.

### Logging PPD in CLTool

Stream and log PPD data with the CLTool using the `-presetPPD -lon` options:

```bash
cltool -c /dev/ttyS2 -presetPPD -lon
```

See the [CLTool page](../software/cltool.md) for more information on using the CLTool.
