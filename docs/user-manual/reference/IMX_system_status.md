# IMX System Status

## Solution Status

### Solution Alignment

Solution alignment occurs when the aiding sensors and the state estimate agree. It indicates that the solution output can be trusted.

#### Heading Alignment

Heading alignment depends on the available heading aiding sensors and the motion conditions.

`INS_STATUS_HDG_ALIGN_COARSE` and `INS_STATUS_HDG_ALIGN_FINE` flags indicate whether the INS heading is aided by any heading sensor (including GPS or magnetometer). More accurate heading sensors (e.g., GPS) take priority over less accurate sensors (e.g., magnetometers), and the INS falls back to the less accurate sensors when the more accurate ones are not available. These alignment flags may drop momentarily when heading aiding transitions from a higher- to a lower-accuracy sensor (e.g., GPS to magnetometer). The `INS_STATUS_HDG_ALIGN_FINE` and `INS_STATUS_HDG_ALIGN_COARSE` flags are not set when no heading aiding is available.

Heading aiding is also indicated when the `INS_STATUS_SOLUTION_MASK` field of `insStatus` equals:

- `INS_STATUS_SOLUTION_NAV`
- `INS_STATUS_SOLUTION_NAV_HIGH_VARIANCE`
- `INS_STATUS_SOLUTION_AHRS`
- `INS_STATUS_SOLUTION_AHRS_HIGH_VARIANCE`

The source of heading aiding is identified by the following flags:

* `INS_STATUS_GNSS_AIDING_HEADING`: dual or single GPS.
* `INS_STATUS_MAG_AIDING_HEADING`: magnetometer, when GPS heading is not available.

### Status Flags

This section lists the commonly used status flags. The complete list of status flags is in `data_sets.h`.

#### INS Status Flags (insStatus)

The INS status flags, **insStatus**, are in the `DID_INS_1`, `DID_INS_2`, `DID_INS_3`, and `DID_SYS_PARAMS` messages. Bitmasks for the **insStatus** flags are defined in `eInsStatusFlags` in `data_sets.h`.

| Flag                         | Description |
|------|-------------|
| INS_STATUS_HDG_ALIGN_COARSE | Heading estimate is usable but outside spec.|
| INS_STATUS_HDG_ALIGN_FINE | Heading estimate is within spec. |
| INS_STATUS_VEL_ALIGN_COARSE | Velocity estimate is usable but outside spec. |
| INS_STATUS_VEL_ALIGN_FINE | Velocity estimate is within spec. |
| INS_STATUS_POS_ALIGN_COARSE | Position estimate is usable but outside spec. |
| INS_STATUS_POS_ALIGN_FINE | Position estimate is within spec. |
| INS_STATUS_GNSS_AIDING_HEADING | INS heading is being corrected by GPS. |
| INS_STATUS_GNSS_AIDING_POS | INS position and velocity are being corrected by GPS. |
| INS_STATUS_GNSS_UPDATE_IN_SOLUTION | GPS update event occurred in INS, potentially causing discontinuity in position path. |
| INS_STATUS_MAG_AIDING_HEADING | INS heading is being corrected by magnetometer. |
| INS_STATUS_NAV_MODE              | AHRS = 0 (no position or velocity), NAV = 1 |
| INS_STATUS_MAG_RECALIBRATING     | Magnetometer is recalibrating. |
| INS_STATUS_MAG_INTERFERENCE_OR_BAD_CAL_OR_NO_CAL | Magnetometer is experiencing interference or calibration is bad. Attention may be required to remove interference (move the device) or recalibrate the magnetometer. |
| INS_STATUS_SOLUTION_MASK         | **0=INS_STATUS_SOLUTION_OFF** – The INS is not running. <br>**1=INS_STATUS_SOLUTION_ALIGNING** – The INS is aligning on startup. <br>**3=INS_STATUS_SOLUTION_NAV** – The INS is in NAV mode and the state estimate is good.   <br>**4=INS_STATUS_SOLUTION_NAV_HIGH_VARIANCE** – The INS is in NAV mode and the state estimate is experiencing high variance. This may be caused by excessive noise on one or more sensors, such as vibration, magnetic interference, poor GPS sky visibility, or GPS multipath errors. See DID_INL2_VARIANCE.   <br>**5=INS_STATUS_SOLUTION_AHRS** – INS is in AHRS mode and the solution is good. There is no valid position correction data from GPS or other aiding sensor. Only the attitude states are estimated.   <br>**6=INS_STATUS_SOLUTION_AHRS_HIGH_VARIANCE** – INS is in AHRS mode and the state estimate has high variance. See DID_INL2_VARIANCE.  <br>**7=INS_STATUS_SOLUTION_VRS** – System is in VRS mode (no earth relative heading) and roll and pitch are good. <br>**8=INS_STATUS_SOLUTION_VRS_HIGH_VARIANCE** – System is in VRS mode (no earth relative heading) but roll and pitch uncertainty has exceeded the threshold. |
| INS_STATUS_RTK_COMPASSING_MASK | **0x00100000=INS_STATUS_RTK_COMPASSING_BASELINE_UNSET** - GPS compassing antenna offsets are not set in flashCfg.<br/>**0x00200000=INS_STATUS_RTK_COMPASSING_BASELINE_BAD** - GPS antenna baseline specified in flashCfg and measured by GPS do not match. |
| INS_STATUS_GNSS_NAV_FIX_MASK | GPS navigation fix type (see eGnssNavFixStatus) |
| INS_STATUS_RTK_COMPASSING_VALID | RTK compassing heading is accurate (RTK fix and hold status). |
| INS_STATUS_RTK_ERROR_MASK | See eInsStatusFlags in data_sets.h. |


#### Hardware Status Flags (hdwStatus)

The hardware status flags, **hdwStatus**, are in the `DID_INS_1`, `DID_INS_2`, `DID_INS_3`, and `DID_SYS_PARAMS` messages. Bitmasks for the **hdwStatus** flags are defined in `eHdwStatusFlags` in `data_sets.h`.

| **Field**                 | **Description** |
| ------------------------- | ---------------------------------------- |
| HDW_STATUS_MOTION_MASK | Unit is moving and NOT stationary |
| HDW_STATUS_GNSS_SATELLITE_RX_VALID | Antenna is connected to the GPS receiver and signal is valid. Unset indicates weak signal or no output from 1 or more enabled GPS receivers |
| HDW_STATUS_STROBE_IN_EVENT | Event occurred on strobe input pin |
| HDW_STATUS_GNSS_TIME_OF_WEEK_VALID | GPS time of week is valid and reported.  Otherwise the timeOfWeek is local system time. |
| HDW_STATUS_SATURATION_MASK | Acc., Gyro, Mag or Baro is saturated |
| HDW_STATUS_SYSTEM_RESET_REQUIRED | System Reset is required for proper function |
| HDW_STATUS_ERR_GNSS_PPS_NOISE | GPS PPS timepulse signal has noise and occurred too frequently |
| HDW_STATUS_MAG_RECAL_COMPLETE | Magnetometer recalibration has finished (when INS_STATUS_MAG_RECALIBRATING is unset). |
| HDW_STATUS_ERR_COM_TX_LIMITED | Communications Tx buffer limited |
| HDW_STATUS_ERR_COM_RX_OVERRUN | Communications Rx buffer overrun |
| HDW_STATUS_ERR_NO_GNSS_PPS | GPS PPS timepulse signal has not been received or is in error |
| HDW_STATUS_GNSS_PPS_TIMESYNC | Time synchronized by GPS PPS |
| HDW_STATUS_BIT_MASK | (BIT) Built-in self-test mask |
| HDW_STATUS_ERR_TEMPERATURE | Temperature outside of operating range |
| HDW_STATUS_RESET_CAUSE_BACKUP_MODE | Reset from backup mode (low-power state w/ CPU off) |
| HDW_STATUS_RESET_CAUSE_WATCHDOG_FAULT | Reset from watchdog fault |
| HDW_STATUS_RESET_CAUSE_SOFT | Reset from software |
| HDW_STATUS_RESET_CAUSE_HDW | Reset from hardware (NRST pin low) |

## Built-in Test (BIT)

Built-in test (BIT) is started by setting `DID_BIT.command` to one of the following values.

```c++
BIT_CMD_FULL_STATIONARY                  = (int)2, // (FULL) Comprehensive test.  Requires system be completely stationary without vibrations. 
BIT_CMD_BASIC_MOVING                     = (int)3, // (BASIC) Ignores sensor output.  Can be run while moving.  This mode is automatically run after bootup.
BIT_CMD_FULL_STATIONARY_POST_CALIBRATION = (int)4, // (FULL POST CAL) Same as BIT_CMD_FULL_STATIONARY, but with the tighter limits a unit meets immediately after calibration. Run only during manufacturing or after infield calibration (DID_INFIELD_CAL); at other times it may fail.
```

BIT takes about 5 seconds to run and is complete when `DID_BIT.state == BIT_STATE_DONE (1)`. All BIT tests except those related to GPS require the system to be stationary to be accurate.

### BIT Hardware Flags (hdwBitStatus)

Hardware BIT flags are in **hdwBitStatus** in the `DID_BIT` message. Bitmasks for the **hdwBitStatus** flags are defined in `eHdwBitStatusFlags` in `data_sets.h`.

| **Field** | **Description** |
|----- | ----- |
| HDW_BIT_PASSED_ALL | All hardware BIT tests passed |
| HDW_BIT_PASSED_NO_GNSS | All self-tests passed without GPS signal |
| HDW_BIT_FAILED_MASK | One of the built-in tests failed |
| HDW_BIT_FAULT_GNSS_NO_COM | No GPS Signal |
| HDW_BIT_FAULT_GNSS_POOR_CNO | Poor GPS signal. Check the antenna. |
| HDW_BIT_FAULT_GNSS_POOR_ACCURACY | Poor GPS accuracy or low number of satellites |

### Calibration BIT Flags (calBitStatus)

Calibration BIT flags are in **calBitStatus** in the `DID_BIT` message. Bitmasks for the **calBitStatus** flags are defined in `eCalBitStatusFlags` in `data_sets.h`.

| **Field** | **Description** |
| ----- | ----- |
| CAL_BIT_PASSED_ALL | Passed all calibration checks |
| CAL_BIT_FAILED_MASK | One of the calibration checks failed |

## Health Monitoring

This section describes common system health monitoring tests.

### Communication Check

To check that the cabling between the unit and the application works after initialization, verify that the expected initial packets are received within 3 seconds.

### Sensor Test (Must Be Stationary)

These tests suit manufacturing and periodic in-field testing. Start by setting `DID_BIT.command = 2`.

| **Test** | **Description** |
| ----- | ----- |
| hdwBitStatus & HDW_BIT_PASSED_ALL | Hardware is good |
| calBitStatus & CAL_BIT_PASSED_ALL | Sensor calibration is good |

### GPS Hardware Test

Start by setting `DID_BIT.command = 2`.

| **Test** | **Description** |
| ----- | ----- |
| hdwBitStatus & HDW_BIT_FAULT_GNSS_NO_COM | No GPS serial communication. |
| hdwBitStatus & HDW_BIT_FAULT_GNSS_POOR_CNO | Poor GPS signal strength. Check the antenna. |

### GPS Lock Test

| **Test** | **Description** |
| ----- | ----- |
| insStatus & INS_STATUS_GNSS_AIDING_POS | GPS is being fused into the INS solution |

### INS Output Valid

| **Test** | **Description** |
| ----- | ----- |
| insStatus & INS_STATUS_HDG_ALIGN_FINE | Attitude estimates are valid |
| insStatus & INS_STATUS_VEL_ALIGN_FINE | Velocity estimates are valid |
| insStatus & INS_STATUS_POS_ALIGN_FINE | Position estimates are valid |

### System Temperature

The system temperature is reported in `DID_SYS_SENSORS.temp`.

### Communication Errors

`HDW_STATUS_COM_PARSE_ERROR_COUNT(DID_SYS_PARAMS.hdwStatus)` is the number of packet parse errors encountered.
