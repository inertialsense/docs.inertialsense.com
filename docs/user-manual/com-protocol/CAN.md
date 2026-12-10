# CAN Protocol

The CAN interface publishes IMX output on a CAN bus. The Inertial Sense CAN implementation is based on the CAN 2.0B specification and uses the message structure and format described below. Classic CAN is configured through the `DID_CAN_CONFIG` data set. The IMX-6 and GPX-1 also support CAN FD, configured through `DID_CANFD_CONFIG` (see [CAN FD](#can-fd)).

## Enable CAN

To enable the CAN bus interface on the IMX, set bit `IO_CONFIG_G1G2_CAN_BUS` in `DID_FLASH_CONFIG.ioConfig`. This bit can be set using the EvalTool **Settings > General > DID_FLASH_CONFIG > ioConfig > Enable CAN Bus on G1,G2** option.

A CAN message is enabled by entering a non-zero value in the `DID_CAN_CONFIG.can_period_mult` field of the desired message. The `can_period_mult` field is an integer that is multiplied by the [data source update period](isb.md#data-source-update-rates) to determine the message broadcast period. Set `can_period_mult` to zero to disable broadcasting of that message.

In the image below, the `CID_INS_TIME` message is set to broadcast once every 10 data source updates.

![CAN configuration in the EvalTool](../images/CanConfig.png)

The baud rate is set by the `DID_CAN_CONFIG.can_setting` field. The following standard baud rates are supported:

- 20 kbps
- 33 kbps
- 50 kbps
- 83 kbps
- 100 kbps
- 125 kbps
- 200 kbps
- 250 kbps
- 500 kbps
- 1000 kbps

The message ID for each message is entered in the `can_transmit_address` field corresponding to that message.

!!! note
    Any message ID greater than 0x7FF is transmitted in the extended ID format.

The values in `DID_CAN_CONFIG` are saved to flash when the module receives a *save persistent messages* command, for example by clicking the **Save Persistent** button in the EvalTool Data Logs tab. At startup, all fields are restored from the saved values.

All messages are disabled when the module receives a *stop broadcasts* command. The fields are restored to the values saved by the most recent *save persistent messages* command at the next startup.

## Hardware

The Inertial Sense module exposes the RxCAN and TxCAN pins. Selecting and implementing a CAN transceiver is left to the user.

| Line | Function |
| ---- | -------- |
| G1   | RxCAN    |
| G2   | TxCAN    |

The Inertial Sense evaluation boards and Rugged units have a built-in transceiver.

## CAN Data Sets (CIDs)

The CAN Data Sets, in the form of C structures, define the format of the output data. The data sets are defined in `src/data_sets_canbus.h` of the Inertial Sense SDK. Each CID carries a subset of the data in the standard Inertial Sense DIDs, generally converted to smaller types and scaled to fit the 8-byte CAN 2.0 payload.

#### CID_INS_TIME

`is_can_time`

INS time output (GMT).

| Field      | Type     | Description                                        |
| ---------- | -------- | -------------------------------------------------- |
| week       | uint32_t | GPS weeks since January 6, 1980        |
| timeOfWeekMs | float    | GPS time of week (since Sunday morning) in milliseconds |

#### CID_INS_STATUS

`is_can_ins_status`

INS status flags

| Field     | Type     | Description                                 |
| --------- | -------- | ------------------------------------------- |
| insStatus | uint32_t | INS status flags (see eInsStatusFlags)      |
| hdwStatus | uint32_t | Hardware status flags (see eHdwStatusFlags) |

#### CID_INS_EULER

`is_can_ins_euler`

Euler angles roll, pitch, and yaw with respect to NED, in radians (scaled by 10000).

| Field  | Type    | Description                        |
| ------ | ------- | ---------------------------------- |
| theta1 | int16_t | Roll (4 decimal places precision)  |
| theta2 | int16_t | Pitch (4 decimal places precision) |
| theta3 | int16_t | Yaw (4 decimal places precision)   |

#### CID_INS_QUATN2B

`is_can_ins_quatn2b`

Quaternion body rotation with respect to NED: W, X, Y, Z (scaled by 10000).

| Field | Type    | Description                    |
| ----- | ------- | ------------------------------ |
| qn2b1 | int16_t | W (4 decimal places precision) |
| qn2b2 | int16_t | X (4 decimal places precision) |
| qn2b3 | int16_t | Y (4 decimal places precision) |
| qn2b4 | int16_t | Z (4 decimal places precision) |

#### CID_INS_QUATE2B

`is_can_ins_quate2b`

Quaternion body rotation with respect to ECEF: W, X, Y, Z (scaled by 10000).

| Field | Type    | Description                    |
| ----- | ------- | ------------------------------ |
| qe2b1 | int16_t | W (4 decimal places precision) |
| qe2b2 | int16_t | X (4 decimal places precision) |
| qe2b3 | int16_t | Y (4 decimal places precision) |
| qe2b4 | int16_t | Z (4 decimal places precision) |

#### CID_INS_UVW

`is_can_uvw`

Velocity U, V, W in the body frame, in meters per second (scaled by 100).

| Field | Type    | Description                    |
| ----- | ------- | ------------------------------ |
| uvw1  | int16_t | U (2 decimal places precision) |
| uvw2  | int16_t | V (2 decimal places precision) |
| uvw3  | int16_t | W (2 decimal places precision) |

#### CID_INS_VE

`is_can_ve`

Velocity in the ECEF (earth-centered, earth-fixed) frame, in meters per second (scaled by 100).

| Field | Type    | Description                      |
| ----- | ------- | -------------------------------- |
| ve1   | int16_t | X (2 decimal places precision)   |
| ve2   | int16_t | Y (2 decimal places precision)   |
| ve3   | int16_t | Z (2 decimal places precision)   |

#### CID_INS_LAT

`is_can_ins_lat`

WGS84 latitude.

| Field | Type   | Description                                               |
| ----- | ------ | --------------------------------------------------------- |
| lat   | double | Latitude (degrees) (more than 8 decimal places precision) |

#### CID_INS_LON

`is_can_ins_lon`

WGS84 longitude.

| Field | Type   | Description                                                |
| ----- | ------ | ---------------------------------------------------------- |
| lon   | double | Longitude (degrees) (more than 8 decimal places precision) |

#### CID_INS_ALT

`is_can_ins_alt`

WGS84 height above ellipsoid and GNSS status flags.

| Field  | Type     | Description                                                  |
| ------ | -------- | ------------------------------------------------------------ |
| alt    | float    | Height above WGS84 ellipsoid (meters)                        |
| status | uint32_t | (see eGnssStatus) GPS status: [0x000000xx] number of satellites used, [0x0000xx00] fix type, [0x00xx0000] status flags |

#### CID_INS_NORTH_EAST

`is_can_north_east`

North and east offset from the reference latitude, longitude, and altitude to the current position.

| Field | Type | Description |
| ----- | ---- | ----------- |
| ned1 | float | North (meters) |
| ned2 | float | East (meters) |

#### CID_INS_DOWN

`is_can_down`

Down offset from the reference latitude, longitude, and altitude, and INS status flags.

| Field | Type | Description |
| ----- | ---- | ----------- |
| ned3 | float | Down (meters) |
| insStatus | uint32_t | INS status flags (see eInsStatusFlags) |

#### CID_INS_ECEF_X

`is_can_ecef_x`

X position in the ECEF (earth-centered, earth-fixed) frame.

| Field | Type | Description |
| ----- | ---- | ----------- |
| ecef1 | double | X (meters) |

#### CID_INS_ECEF_Y

`is_can_ecef_y`

Y position in the ECEF (earth-centered, earth-fixed) frame.

| Field | Type | Description |
| ----- | ---- | ----------- |
| ecef2 | double | Y (meters) |

#### CID_INS_ECEF_Z

`is_can_ecef_z`

Z position in the ECEF (earth-centered, earth-fixed) frame.

| Field | Type | Description |
| ----- | ---- | ----------- |
| ecef3 | double | Z (meters) |

#### CID_INS_MSL

`is_can_msl`

Height above mean sea level.

| Field | Type | Description |
| ----- | ---- | ----------- |
| msl | float | MSL (meters) |

#### CID_PREINT_PX

`is_can_preint_imu_px`

Preintegrated IMU delta theta and delta velocity (X axis) and integral period, in the body/IMU frame, from IMU 0.

| Field | Type | Description |
| ----- | ---- | ----------- |
| theta0 | int16_t | Delta theta (rad, scaled by 1000, 3 decimal places precision) |
| vel0 | int16_t | Delta velocity (m/s, scaled by 100, 2 decimal places precision) |
| dt | uint16_t | Integral period (seconds, scaled by 1000) |

#### CID_PREINT_QY

`is_can_preint_imu_qy`

Preintegrated IMU delta theta and delta velocity (Y axis) and integral period, in the body/IMU frame, from IMU 0.

| Field | Type | Description |
| ----- | ---- | ----------- |
| theta1 | int16_t | Delta theta (rad, scaled by 1000, 3 decimal places precision) |
| vel1 | int16_t | Delta velocity (m/s, scaled by 100, 2 decimal places precision) |
| dt | uint16_t | Integral period (seconds, scaled by 1000) |

#### CID_PREINT_RZ

`is_can_preint_imu_rz`

Preintegrated IMU delta theta and delta velocity (Z axis) and integral period, in the body/IMU frame, from IMU 0.

| Field | Type | Description |
| ----- | ---- | ----------- |
| theta2 | int16_t | Delta theta (rad, scaled by 1000, 3 decimal places precision) |
| vel2 | int16_t | Delta velocity (m/s, scaled by 100, 2 decimal places precision) |
| dt | uint16_t | Integral period (seconds, scaled by 1000) |

#### CID_DUAL_PX

`is_can_dual_imu_px`

Dual IMU gyro and accelerometer values from IMU 0.

| Field | Type | Description |
| ----- | ---- | ----------- |
| theta0 | int16_t | Theta (rad/s, scaled by 1000, 3 decimal places precision) |
| vel0 | int16_t | Acceleration (m/s<sup>2</sup>, scaled by 100, 2 decimal places precision) |
| status | uint32_t | IMU status (see eImuStatus) |

#### CID_DUAL_QY

`is_can_dual_imu_qy`

Dual IMU gyro and accelerometer values from IMU 0.

| Field | Type | Description |
| ----- | ---- | ----------- |
| theta1 | int16_t | Theta (rad/s, scaled by 1000, 3 decimal places precision) |
| vel1 | int16_t | Acceleration (m/s<sup>2</sup>, scaled by 100, 2 decimal places precision) |
| status | uint32_t | IMU status (see eImuStatus) |

#### CID_DUAL_RZ

`is_can_dual_imu_rz`

Dual IMU gyro and accelerometer values from IMU 0.

| Field | Type | Description |
| ----- | ---- | ----------- |
| theta2 | int16_t | Theta (rad/s, scaled by 1000, 3 decimal places precision) |
| vel2 | int16_t | Acceleration (m/s<sup>2</sup>, scaled by 100, 2 decimal places precision) |
| status | uint32_t | IMU status (see eImuStatus) |

#### CID_GNSS1_POS

`is_can_gnss_pos_status`

GNSS status flags and mean carrier-to-noise ratio.

| Field | Type | Description |
| ----- | ---- | ----------- |
| status | uint32_t | (see eGnssStatus) GPS status: [0x000000xx] number of satellites used, [0x0000xx00] fix type, [0x00xx0000] status flags |
| cnoMean | uint32_t | (dBHz) Average of all satellite carrier to noise ratios (signal strengths) that are non-zero |

#### CID_GNSS1_RTK_POS_REL

`is_can_gnss_rtk_rel`

RTK positioning performance metrics.

| Field | Type | Description |
| ----- | ---- | ----------- |
| arRatio | uint8_t | Ambiguity resolution ratio factor for validation |
| differentialAge | uint8_t | Age of differential (seconds) |
| distanceToBase | float | Distance to Base (m) |
| headingToBase | int16_t | Angle from north to vectorToBase in local tangent plane. (rad, scaled by 1000) |

#### CID_GNSS2_RTK_CMP_REL

`is_can_gnss_rtk_rel`

RTK compassing performance metrics.

| Field | Type | Description |
| ----- | ---- | ----------- |
| arRatio | uint8_t | Ambiguity resolution ratio factor for validation |
| differentialAge | uint8_t | Age of differential (seconds) |
| distanceToBase | float | Distance to Base (m) |
| headingToBase | int16_t | Angle from north to vectorToBase in local tangent plane. (rad, scaled by 1000) |

#### CID_ROLL_ROLLRATE

`is_can_roll_rollRate`

INS roll estimate and the roll rate from each IMU.

| Field | Type | Description |
| ----- | ---- | ----------- |
| insRoll | int16_t | INS roll (rad, scaled by 10000, 4 decimal places precision) |
| pImu1 | int16_t | IMU 1 roll rate (rad/s, scaled by 1000, 3 decimal places precision) |
| pImu2 | int16_t | IMU 2 roll rate (rad/s, scaled by 1000, 3 decimal places precision) |

## CAN FD

The IMX-6 and GPX-1 support CAN FD. The IMX-5 has no CAN FD hardware and ignores the CAN FD setting.

In CAN FD mode, each message (FDCID) carries the data of one DID in native `float` and `double` precision, instead of splitting it across several fixed-point 8-byte CAN 2.0 frames. Frames with a payload larger than 8 bytes use CAN FD framing with bit-rate switching (BRS). The data phase runs at 4 times the nominal baud rate, up to 2 Mbps.

### Enable CAN FD

Write the configuration to `DID_CANFD_CONFIG` instead of `DID_CAN_CONFIG`. Both use the same `can_config_t` structure. A write to `DID_CANFD_CONFIG` sets bit 15 of `can_setting` (`CAN_BAUDRATE_KBPS_FD_ENABLE`, `0x8000`), and a write to `DID_CAN_CONFIG` clears it. The lower bits of `can_setting` hold the nominal baud rate in kbps. If the baud rate is not valid, CAN FD falls back to 500 kbps (classic CAN falls back to 100 kbps).

In CAN FD mode, the `can_period_mult` and `can_transmit_address` arrays are indexed by FDCID (`canfd_cid_t`) instead of CID. A transmit address that is 0 or greater than `0x1FFFFFFF` is replaced by the default `(0xFF << 21) + FDCID`. Messages are transmitted in ascending order of transmit address.

### CAN FD Data Sets (FDCIDs)

The CAN FD data sets are defined in `src/data_sets_canbus.h` of the Inertial Sense SDK. Payloads that do not match a valid CAN FD frame length are zero-padded to the next valid length (12, 16, 20, 24, 32, 48, or 64 bytes).

| FDCID | Index | Source DID | Structure | Payload (bytes) |
| ----- | ----- | ---------- | --------- | --------------- |
| `FDCID_INS_1` | 0 | `DID_INS_1` | `is_canfd_ins1` | 64 |
| `FDCID_INS_2` | 1 | `DID_INS_2` | `is_canfd_ins2` | 16 |
| `FDCID_INS_3` | 2 | `DID_INS_3` | `is_canfd_ins3` | 4 |
| `FDCID_INS_4` | 3 | `DID_INS_4` | `is_canfd_ins4` | 52 (64-byte frame) |
| `FDCID_PIMU` | 4 | `DID_PIMU` | `is_canfd_pimu` | 32 |
| `FDCID_IMU` | 5 | `DID_IMU` | `is_canfd_imu` | 28 (32-byte frame) |
| `FDCID_GNSS1_POS` | 6 | `DID_GNSS1_POS` | `is_canfd_gnss_pos` | 8 |
| `FDCID_GNSS2_POS` | 7 | `DID_GNSS2_POS` | `is_canfd_gnss_pos` | 8 |
| `FDCID_GNSS1_RTK_POS_REL` | 8 | `DID_GNSS1_RTK_POS_REL` | `is_canfd_gnss_rtk_rel` | 16 |
| `FDCID_GNSS2_RTK_CMP_REL` | 9 | `DID_GNSS2_RTK_CMP_REL` | `is_canfd_gnss_rtk_rel` | 16 |

#### is_canfd_ins1

| Field | Type | Description |
| ----- | ---- | ----------- |
| week | uint32_t | Weeks since January 6, 1980 |
| timeOfWeek | double | Time of week (s) |
| insStatus | uint32_t | INS status flags (`eInsStatusFlags`) |
| hdwStatus | uint32_t | Hardware status flags (`eHdwStatusFlags`) |
| theta[3] | float | Euler angles roll, pitch, yaw with respect to NED (rad) |
| uvw[3] | float | Body-frame velocity U, V, W (m/s) |
| lat | double | WGS84 latitude (deg) |
| lon | double | WGS84 longitude (deg) |
| alt | float | WGS84 height above ellipsoid (m) |

#### is_canfd_ins2

| Field | Type | Description |
| ----- | ---- | ----------- |
| qn2b[4] | float | Quaternion body rotation with respect to NED: W, X, Y, Z |

#### is_canfd_ins3

| Field | Type | Description |
| ----- | ---- | ----------- |
| msl | float | Height above mean sea level (m) |

#### is_canfd_ins4

| Field | Type | Description |
| ----- | ---- | ----------- |
| qe2b[4] | float | Quaternion body rotation with respect to ECEF: W, X, Y, Z |
| ve[3] | float | ECEF velocity X, Y, Z (m/s) |
| ecef[3] | double | ECEF position X, Y, Z (m) |

#### is_canfd_pimu

| Field | Type | Description |
| ----- | ---- | ----------- |
| theta[3] | float | Delta theta X, Y, Z in the body/IMU frame (rad) |
| vel[3] | float | Delta velocity X, Y, Z in the body/IMU frame (m/s) |
| dt | float | Integration period of delta theta and delta velocity (s) |
| status | uint32_t | IMU status (`eImuStatus`) |

#### is_canfd_imu

| Field | Type | Description |
| ----- | ---- | ----------- |
| pqr[3] | float | Angular rate P, Q, R in the body/IMU frame (rad/s) |
| acc[3] | float | Acceleration X, Y, Z in the body/IMU frame (m/s²) |
| status | uint32_t | IMU status (`eImuStatus`) |

#### is_canfd_gnss_pos

| Field | Type | Description |
| ----- | ---- | ----------- |
| status | uint32_t | GNSS status (`eGnssStatus`): [0x000000xx] satellites used, [0x0000xx00] fix type, [0x00xx0000] status flags |
| cnoMean | float | Mean of all non-zero satellite carrier-to-noise ratios (dBHz) |

#### is_canfd_gnss_rtk_rel

| Field | Type | Description |
| ----- | ---- | ----------- |
| arRatio | float | Ambiguity resolution ratio |
| differentialAge | float | Age of the differential correction (s) |
| distanceToBase | float | Distance to the base station (m) |
| headingToBase | float | Angle from north to the vector to the base in the local tangent plane (rad) |
