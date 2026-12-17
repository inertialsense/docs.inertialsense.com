# Ground Vehicle Dead Reckoning

## Overview

The IMX integrates IMU data to dead reckon (estimate position and velocity) when a GPS position fix is not available. The position error during dead reckoning depends on several factors, including system runtime, the motion experienced, and sensor bias stability.

Knowledge of the vehicle's kinematic constraints is applied to reduce drift and improve the position estimate.

## Installation

!!! important
    The IMX must remain fixed relative to the vehicle. Any shift in the IMX location relative to the vehicle degrades the dead reckoning solution.

!!! important
    Heavy vibration can degrade the IMX measurements and the dead reckoning solution.

1. Mount the IMX and GNSS antenna at fixed locations on the vehicle.
2. Set the GPS antenna offsets relative to the IMX origin, in meters, in **EvalTool > Data Sets > DID_FLASH_CONFIG > gnss1AntOffset[0..2]** (X, Y, Z).

### Enabling

Dead reckoning is enabled by setting `DID_FLASH_CONFIG.dynamicModel` to 4 (ground vehicle). This is done automatically during learning mode and stored in flash memory.

### Learning Mode

Use learning mode after installation and after any change in the IMX position relative to the vehicle. Learning estimates the vehicle kinematic calibration used during normal operation.

#### Learning Mode Instructions

1. **Start** learning mode.
2. Drive with enough motion for learning. Learning has converged when the EvalTool `GV: Cal` indicator in the INS tab turns green (`DID_GROUND_VEHICLE.status & GV_STATUS_LEARNING_CONVERGED` is not zero). Either of the following patterns is typically adequate:
    - At least 200 meters straight, 5 left turns (+90 degrees), and 5 right turns.
    - Three figure-eight patterns.
3. **Stop** learning and save the kinematic calibration to flash memory.

##### Using the EvalTool

![EvalTool ground vehicle start](images/evaltool_gv_start.png)

![EvalTool ground vehicle stop](images/evaltool_gv_stop.png)

From the EvalTool INS tab:

1. Click the `GV:` button to show the ground vehicle options.
2. Click the `Start` button to clear and start learning.
3. Click the `Stop` button to stop learning and save the kinematic calibration to flash memory.

##### Using the DID_GROUND_VEHICLE Message

1. Enable learning mode by setting `DID_GROUND_VEHICLE.mode` to one of the following commands. `DID_GROUND_VEHICLE.mode` then changes to 1 while the system is in learning mode, and to 0 when learning mode is off.

    - **2 "Start"** - Start learning from the user-supplied values in `DID_GROUND_VEHICLE.transform`.
    - **3 "Resume"** - Start learning from the existing calibration.
    - **4 "Clear & Start"** - Set the transform to zero and start aggressive learning. This is the same as the **Start** button in the EvalTool INS tab.
    - **5 "Stop & Save"** - End learning mode and save the kinematic calibration to flash memory.

2. To end learning and save the kinematic calibration to flash memory, set `DID_GROUND_VEHICLE.mode` to 5.

### Wheel Encoder Input (Optional)

Wheel encoder input is optional for dead reckoning and improves performance by constraining drift along the direction of travel. See [Wheel Encoders](wheel_encoder.md) for connection, configuration, and verification.

## Examples

See the [dead reckoning examples](dead_reckoning_examples.md).

<a href="https://inertialsense.com/"><center>

![Inertial Sense logo](../../images/IS_LOGO_BLACK_F03.svg)

</center></a>
