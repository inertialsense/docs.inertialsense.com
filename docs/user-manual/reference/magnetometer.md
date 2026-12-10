# Magnetometer

The magnetometer is used to estimate heading when the system:

1. is in AHRS mode,
2. has no GPS fix, or
3. has a GPS fix and constant velocity (non-accelerating motion).

For accurate heading under these conditions, the magnetometer must be calibrated. Recalibration can be initiated externally or automatically. In both modes, a slower background calibration runs continuously to adapt the calibration to changes in the local magnetic environment. All magnetometer calibration is stored in flash memory and is available at bootup.

## Disable Magnetometer Updates

Magnetometer fusion into the INS and AHRS filter can be disabled by setting bit `SYS_CFG_BITS_DISABLE_MAGNETOMETER_FUSION` (0x00001000) of `DID_FLASH_CONFIG.sysCfgBits`.

## Magnetometer Recalibration

Occasionally the magnetometer requires a complete recalibration, which replaces the old calibration with a new one. Recalibration is initiated either externally or automatically. The choice of mode depends on the use case and allows flexibility in integrated product design.

### External Recalibration

External recalibration lets the product designer decide when the end user recalibrates the system, and implement the workflow that suits their customers. It is also needed where automatic recalibration is not possible because the quality of the magnetometer calibration is not observable, such as in AHRS operation, during extended periods without motion, or without a GNSS fix. External recalibration is triggered by a command from the application managing the IMX. The IMX reports the quality of the magnetometer calibration in its status flags and leaves the timing of a recalibration to the product designer. `INS_STATUS_MAG_INTERFERENCE_OR_BAD_CAL_OR_NO_CAL` indicates the quality of the magnetometer calibration (see [system status flags](IMX_system_status.md#status-flags)).

During calibration, keep the system clear of steel, iron, magnets, and other ferrous materials (e.g., steel desks, tables, building structures). Attach the IMX to the system it operates in, and rotate them together during calibration.

**Magnetometer recalibration procedure:**

1. Set `DID_MAG_CAL.state` to either:
    * `MAG_CAL_STATE_MULTI_AXIS` (1) for multi-axis calibration, which is more accurate and requires 360° rotation about two different axes.
    * `MAG_CAL_STATE_SINGLE_AXIS` (2) for single-axis calibration, which is less accurate and requires 360° rotation about one axis.
2. Rotate the system accordingly.

**Recalibration is complete when either:**

1. The `INS_STATUS_MAG_RECALIBRATING` bit of the `insStatus` word is zero. The `insStatus` word is in the standard INS output messages (`DID_INS_1`, `DID_INS_2`, `DID_INS_3`, and `DID_INS_4`), or
2. `DID_MAG_CAL.progress` is 100.

Recalibration progress, as a percentage (0–100%), is reported in `DID_MAG_CAL.progress`. The recalibration can be canceled and the prior calibration kept at any time by setting `DID_MAG_CAL.state` to `MAG_CAL_STATE_ABORT` (101).

The "Mag used" indicator in the EvalTool INS tab is green when magnetometer data is fused into the solution, black when it is not, and red during recalibration.

Example code:

```c++
#include "com_manager.h"
// Set DID_MAG_CAL.state = 1 for multi-axis recalibration
uint32_t value = MAG_CAL_STATE_MULTI_AXIS;
comManagerSendData(port, &value, DID_MAG_CAL, sizeof(value), offsetof(mag_cal_t, state));
// Request DID_MAG_CAL periodically to observe the percent complete in DID_MAG_CAL.progress
comManagerGetData(port, DID_MAG_CAL, 0, 0, 1);
```

### Automatic Recalibration

Automatic recalibration is useful where it is not practical for the user to start a calibration. In this mode, the system determines that it needs to be recalibrated and recalibrates during normal operation. While the system recalibrates, the uncalibrated magnetometer data is used to keep the INS heading from drifting, but it does not provide heading measurements to the state estimator. Enable this feature by setting bit `SYS_CFG_BITS_AUTO_MAG_RECAL` (0x00000004) of the `DID_FLASH_CONFIG.sysCfgBits` nonvolatile word.

```c++
// Enable automatic magnetometer calibration.
DID_FLASH_CONFIG.sysCfgBits |= SYS_CFG_BITS_AUTO_MAG_RECAL;
// Disable automatic magnetometer calibration.
DID_FLASH_CONFIG.sysCfgBits &= ~SYS_CFG_BITS_AUTO_MAG_RECAL;
```

## Magnetometer Continuous Calibration

Continuous calibration improves the magnetometer calibration slowly over time, which reduces the need for recalibration. It always runs in the background.

## Magnetometer Calibration Settings

The magnetometer calibration algorithm produces higher-quality calibrations when more data is collected across multiple axes of rotation. In some use cases, collecting data beyond a single axis is impractical or impossible. A flash setting configures the data requirement for magnetometer calibration:

* **Single-axis calibration** requires a full rotation about the yaw axis (relative to Earth). Data collected from motion about other axes is used but not required. Once a full rotation is completed, the calibration is calculated and the online continuous calibration starts.
* **Multi-axis calibration** requires data collected across at least two axes, one of which is the yaw axis. It has no specific rotation requirement about any axis, but data must be collected across a sufficient angular span. `DID_MAG_CAL.progress` reports the percentage of the required data collected. When it reaches 100%, the calibration is calculated and the online continuous calibration continues to run.

```c++
/*! Magnetometer recalibration mode (see eMagCalState). 1 = multi-axis, 2 = single-axis */
SYS_CFG_BITS_MAG_RECAL_MODE_MASK = (int)0x00000700,
SYS_CFG_BITS_MAG_RECAL_MODE_OFFSET = 8,
```
