# RTK Base Configuration

!!! note
    If you are using an **NTRIP** service or a **third-party base station** instead of your own base station, skip this page and see the [NTRIP](rtk_ntrip.md) page or the setup instructions for the third-party base station. **NTRIP services** do not require additional setup.

An essential part of an RTK system is the base station, which supplies correction messages from a known, surveyed location to the RTK rover. The IMX rover supports RTCM3 and u-blox correction messages.

![RTK base station diagram](images/RTKDiagram_Base_Station.png)

## Surveying In Base Position

!!! important
    The accuracy of the base position directly affects the absolute position accuracy of the rover. The base position must be surveyed in for the rover to achieve absolute position accuracy.

A base survey cannot run while base correction output messages are enabled. Starting a survey automatically disables base correction output.

The base position is stored in `DID_FLASH_CONFIG.refLla` and transmitted to the rover during RTK operation. The following steps describe how to survey in the base position.

1. **Mount the base station in a fixed location** - The location must not change during or after the survey.

2. **Set the survey-in parameters** - This can be done with the EvalTool or programmatically using the `DID_SURVEY_IN` data set.

### Using the [EvalTool](../software/evaltool.md)

1. Navigate to **Settings > RTK > Base Mode**.
2. In the **Survey In** section, select one of the following states:

    - **Manual** - Direct entry of the base position.
    - **Average GPS 3D** - Requires a standard GPS 3D fix (non-RTK mode) for the survey.<sup>*</sup>
    - **Average RTK Float** - Requires RTK float for the survey.<sup>*</sup>
    - **Average RTK Fix** - Requires RTK fix for the survey.

3. Use the slider to select the survey-in duration. Generally, a longer survey gives a more accurate result.

4. Click the **Start** button.

<sup>*</sup> The averaging methods do not start until their minimum requirements are met. The system waits until the requirements are met and then begins the survey.

!!! note
    The current survey estimate is shown in the Position area above the Survey In section. When the survey completes successfully, the result is stored in flash memory (`DID_FLASH_CONFIG.refLla`) and changes only if the survey is run again.

### Using DID_SURVEY_IN

1. If the base location is known, it can be entered directly in `DID_FLASH_CONFIG.refLla`.

2. Set `DID_SURVEY_IN.maxDurationSec`, the maximum time in seconds the survey runs. It is ignored when set to 0.

3. Set `DID_SURVEY_IN.minAccuracy`, the horizontal accuracy in meters at which the survey completes before `maxDurationSec`. It is ignored when set to 0.

4. Set `DID_SURVEY_IN.state` to begin the survey with the desired method:

    - **2 = Average GPS 3D** - Requires a standard GPS 3D fix (non-RTK mode) or better.<sup>*</sup>
    - **3 = Average RTK Float** - Requires RTK float or better.<sup>*</sup>
    - **4 = Average RTK Fix** - Requires RTK fix.

<sup>*</sup> The averaging methods do not start until their minimum requirements are met. The system waits until the requirements are met and then begins the survey.

## Communications Setup

### Radio

The base IMX must be configured to stream base corrections to the radio, which broadcasts them to the rover.

#### [EvalTool](../software/evaltool.md)

1. Open the COM port for the IMX under **Settings > Serial Ports**.
2. Navigate to **Settings > RTK > Base Mode**.
3. Under **Correction Output**, find the fields for serial port 0, serial port 1, and USB. Select the serial port that transmits the corrections; this port must be connected to the radio. Choose one of the options below, and leave the unused serial ports off.
    - **GPS1 - RTCM3**: Output standard RTCM3 messages.
    - **GPS1 - uBlox**: Output u-blox messages. These provide more accuracy but require significantly more bandwidth.
4. Set the **Data Rate (ms)** field, the time in milliseconds between message outputs (for example, 1000 ms means one message per second). It is usually best to match `DID_FLASH_CONFIG.startupGnssDtMs`.
5. Enter the base station position in the **Position** section so that the base transmits accurate corrections. If the base station location is unknown, see [Surveying In Base Position](#surveying-in-base-position).
6. Click **Apply** and reset the IMX. The unit starts up in base station mode. Verify that the base station is working in the **Status** section, which shows the radio serial port and the message type, for example `SER1:UBX`.
7. Navigate to **Data Sets > `DID_EVB_FLASH_CFG`** and set:
    - `cbPreset` - Set to `0x3` to enable the Digi XBee Pro SX module.
    - `radioPID` - Radio preamble ID. Must match the rover radio (`0x0` to `0x9`).
    - `radioNID` - Radio network ID. Must match the rover radio (`0x0` to `0x7FFF`).
    - `radioPowerLevel` - Radio output power level (0 = 20 dBm, 1 = 27 dBm, 2 = 30 dBm).
8. Reset the EVB-2. The base radio setup is complete.

For more information on `DID_EVB_FLASH_CFG`, see [DID Descriptions](../com-protocol/DID-descriptions.md).

#### [CLTool](../software/cltool.md)

The RTK configuration bits must be set manually when using the CLTool. Use the following command line arguments when running the CLTool from a terminal.

- `-c #` - Open the COM port of the IMX. On Windows, use the COM port name, e.g. `COM7`. On Linux, use the device path, e.g. `/dev/ttyUSB0`.
- `-baud=#` - Set the baud rate for communications output. The value depends on the setup; lower-quality radios may need a lower baud rate (e.g. 57600).
- `-imxFlashCfg=RTKCfgBits=#` - Configure the unit to output base corrections. For the available options, see [eRTKConfigBits](../com-protocol/DID-descriptions.md#rtk-configuration).

Example:

```bash
cltool.exe -c COM29 -baud=57600 -imxFlashCfg=RTKCfgBits=0x80
```

!!! warning
    If the base station is not communicating properly, verify that the baud rate matches that of the radios. The rate depends on the radio type.

### TCP/IP

#### [CLTool](../software/cltool.md)

The RTK configuration bits must be set manually when using the CLTool. Pass the following arguments to the CLTool when running it from a terminal.

- `-c #` - Open the COM port of the IMX. On Windows, use the COM port name, e.g. `COM7`. On Linux, use the device path, e.g. `/dev/ttyUSB0`.
- `-baud=#` - Set the baud rate for communications output.
- `-imxFlashCfg=RTKCfgBits=#` - Configure the unit to output base corrections. For the available options, see [eRTKConfigBits](../com-protocol/DID-descriptions.md#rtk-configuration).
- `-base=tcp://:#` - Open the TCP port over which corrections are transmitted. Choose any unused port number. An IP address may be given before the colon.

Example:

```bash
cltool.exe -c COM29 -baud=921600 -imxFlashCfg=RTKCfgBits=0x10 -base=tcp://:7777
```

!!! important
    If the console displays the error **"Failed to open port at COMx"**, reset the device immediately after attempting to change the baud rate in the CLTool.
