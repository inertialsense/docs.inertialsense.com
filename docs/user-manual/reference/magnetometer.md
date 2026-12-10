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

1. Set `DID_MAG_CAL.state` to one of the recalibration commands in the table below. `MAG_CAL_STATE_MULTI_AXIS` (1) is more accurate and requires 360° rotation about two different axes. `MAG_CAL_STATE_SINGLE_AXIS` (2) is less accurate and requires 360° rotation about one axis.
2. Rotate the system accordingly.

| Command | Value | Description |
| ------- | ----- | ----------- |
| `MAG_CAL_STATE_MULTI_AXIS` | 1 | Multi-axis recalibration. Completes when the algorithm's coverage criteria are met and the sphere fit reaches 70% (`MAG_CAL_HOLD_BASIC_PCT`). |
| `MAG_CAL_STATE_SINGLE_AXIS` | 2 | Single-axis recalibration (360° rotation about the yaw axis). |
| `MAG_CAL_STATE_MULTI_AXIS_EXTENDED` | 3 | Multi-axis recalibration that keeps collecting until the sphere fit reaches 85% (`MAG_CAL_HOLD_TARGET_PCT`), or until `MAG_CAL_STATE_FINISH`. |
| `MAG_CAL_STATE_MULTI_AXIS_MANUAL` | 4 | Multi-axis recalibration that keeps collecting until every cell of the coverage map is populated, or until `MAG_CAL_STATE_FINISH`. |
| `MAG_CAL_STATE_MULTI_AXIS_CLASSIC` | 5 | Multi-axis recalibration with the original completion criteria (data across at least two axes, one of them yaw, over a sufficient angular span) and no sphere-fit hold. Generally lower quality than `MAG_CAL_STATE_MULTI_AXIS`. |
| `MAG_CAL_STATE_ABORT` | 101 | Cancels the recalibration and keeps the prior calibration. |
| `MAG_CAL_STATE_FINISH` | 102 | Accepts the data collected so far, without the acceptance checks, then applies and saves the calibration. With low coverage this can produce a poor calibration, so confirm with the user first. |

While a recalibration runs, `DID_MAG_CAL.state` reads `MAG_CAL_STATE_RECAL_RUNNING` (200). It reads `MAG_CAL_STATE_RECAL_COMPLETE` (201) when the recalibration is complete, and `MAG_CAL_STATE_RECAL_MODE_NOT_SUPPORTED` (202) if the requested mode is not supported.

**Recalibration is complete when either:**

1. The `INS_STATUS_MAG_RECALIBRATING` bit of the `insStatus` word is zero. The `insStatus` word is in the standard INS output messages (`DID_INS_1`, `DID_INS_2`, `DID_INS_3`, and `DID_INS_4`), or
2. `DID_MAG_CAL.progress` is 100.

Recalibration progress, as a percentage (0–100%), is reported in `DID_MAG_CAL.progress`. It reaches 100 only after the calibration has been applied. The recalibration can be canceled and the prior calibration kept at any time by setting `DID_MAG_CAL.state` to `MAG_CAL_STATE_ABORT` (101).

The "Mag used" indicator in the EvalTool INS tab is:

- green when magnetometer data is fused into the solution,
- yellow when it is fused but interference or a bad calibration is detected (`INS_STATUS_MAG_INTERFERENCE_OR_BAD_CAL_OR_NO_CAL`),
- red during recalibration,
- black when magnetometer data is not fused.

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

### Calibration Status and Coverage (DID_MAG_CAL_COVERAGE)

`DID_MAG_CAL_COVERAGE` (`mag_cal_coverage_t`) is a read-only data set that reports the calibration state in more detail than `DID_MAG_CAL`. Use it to monitor a recalibration and to guide the user through it. Its main fields are:

| Field | Description |
| ----- | ----------- |
| `lifecycle` | Calibration state (`eMagCalLifecycle`): not calibrated, collecting, fitting, complete, aborted, not supported, or calibrated. |
| `reason` | Why a recalibration is not advancing or the fit was not accepted (`eMagCalReason`), for example rotation too slow, wrong rotation axis, unsteady field, or holding for a better sphere fit. |
| `quality` | Quality of the current calibration (`eMagCalQuality`): none, poor, degraded, good, or unknown. `qualityWhy` gives the reason when it is not good. |
| `progressPct` | Percentage (0–100) of the required coverage collected. Capped at 99 until the calibration is complete. |
| `coveragePct` | Percentage of all coverage-map cells that hold enough samples (informational). |
| `fitQuality` | Calibration quality metric (lower is better), compared with `DID_FLASH_CONFIG.magCalibrationQualityThreshold`. |
| `poseDir`, `guidePhase`, `poseErrDeg`, `ringPct`, `gravDir` | Guidance for the user: which part of the device to point at the floor, and how far the turn about the vertical has progressed. |
| `required`, `cells` | Coverage map of 128 equal-area cells of field direction in the sensor frame: which cells are required, and the sample count in each. |

The SDK file `ISMagCalCoverage.h` provides helper functions for the coverage map, such as `magCalSphereFitPctOf()`.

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
