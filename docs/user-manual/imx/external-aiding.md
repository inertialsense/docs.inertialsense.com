# External Aiding

## Overview

External aiding lets a host computer or an external sensor feed observations directly into the IMX EKF, independent of any GNSS receiver. This is useful when the platform has a sensor the IMX cannot otherwise access, for example a second INS, a vision or SLAM system, an alternate GNSS receiver, an airspeed (pitot) sensor, a compass, or an RTK correction service running on the host.

Seven data sets are available:

| DID                          | Struct                    | Observation                          | Fused by the EKF |
| ----------------------------- | -------------------------- | ------------------------------------- | :---------------: |
| `DID_EXT_AIDING_POS`          | `ext_aiding_pos_t`         | Position                              | Yes |
| `DID_EXT_AIDING_VEL`          | `ext_aiding_vel_t`         | Velocity                              | Yes |
| `DID_EXT_AIDING_SPEED`        | `ext_aiding_speed_t`       | Scalar speed (3D or horizontal)       | Yes |
| `DID_EXT_AIDING_DIR_SPEED`    | `ext_aiding_dir_speed_t`   | Directional speed (e.g., airspeed)    | Yes |
| `DID_EXT_AIDING_HEADING`      | `ext_aiding_heading_t`     | Heading (true, magnetic, or course)   | Yes |
| `DID_EXT_AIDING_ATTITUDE`     | `ext_aiding_attitude_t`    | Full attitude (Euler or quaternion)   | Yes |
| `DID_EXT_IMU`                 | `imu_t`                    | Gyro/accel                            | No — see [below](#did_ext_imu) |

All seven are independent: supply the ones that match your sensors. Each of the six fused types carries its own measurement time (`timeMs`, given as GNSS time of week or as latency; see [Measurement Time](#measurement-time)) and an observation variance (or, for attitude, a full covariance matrix). An invalid variance causes the observation to be discarded.

!!! important
    A non-positive variance (or, for `DID_EXT_AIDING_ATTITUDE`, a non-positive covariance diagonal) causes the entire observation to be discarded by the EKF. The variance must reflect a realistic, non-zero uncertainty of the measurement. Do not use zero to mean "perfect" or "unknown."

## Position and Velocity

```c
/** Status bits of the external aiding observations. The low nibble holds the frame of measurement
 *  for ext_aiding_pos_t / ext_aiding_vel_t (0 is not a valid frame), or the type for the other
 *  messages. The time bits select how timeMs is interpreted, in every message. */
enum eExtAidingStatus
{
    EXT_AIDING_FRAME_MASK           = 0x0000000F,  // Mask for the frame of measurement
    EXT_AIDING_FRAME_ECEF           = 1,           // ECEF frame
    EXT_AIDING_FRAME_NED            = 2,           // NED frame
    EXT_AIDING_FRAME_BODY           = 3,           // Body frame
    EXT_AIDING_STATUS_TIME_MASK     = 0x00000300,  // Bitmask for how timeMs is interpreted
    EXT_AIDING_STATUS_TIME_TOW_MS   = 0x00000000,  // timeMs is GNSS time of week (ms)
    EXT_AIDING_STATUS_TIME_LATENCY  = 0x00000100,  // timeMs is latency from IMU time (ms)
};

/** (DID_EXT_AIDING_POS) External aiding position observation, supplied by a host or external
 *  sensor as an input to the INS/EKF. Position is in ECEF, or in NED relative to the reference
 *  LLA (refLla), as selected by status; var is expected in NED. */
typedef struct PACKED
{
    uint32_t   timeMs;       // (ms) Time of measurement: GNSS time of week, or latency before reception (see eExtAidingStatus)
    uint32_t   status;       // Status bitfield; set (status & EXT_AIDING_FRAME_MASK) to frame: 1=ECEF, 2=NED (see eExtAidingStatus)
    double     pos[3];       // position {x,y,z} (m)
    float      offset[3];    // point of measurement relative to IMU origin in IMU/body frame {x,y,z} (m)
    float      var[3];       // observation variance, per axis, in NED (m^2). Must be non-zero or the observation is discarded.
} ext_aiding_pos_t;

/** (DID_EXT_AIDING_VEL) External aiding velocity observation, supplied by a host or external
 *  sensor as an input to the INS/EKF. Velocity is in the frame selected by status; var is
 *  expected in body axes when that frame is Body, and in NED otherwise. */
typedef struct PACKED
{
    uint32_t   timeMs;       // (ms) Time of measurement: GNSS time of week, or latency before reception (see eExtAidingStatus)
    uint32_t   status;       // Status bitfield; set (status & EXT_AIDING_FRAME_MASK) to frame: 1=ECEF, 2=NED, 3=Body (see eExtAidingStatus)
    float      vel[3];       // velocity {vx,vy,vz} (m/s)
    float      offset[3];    // point of measurement relative to IMU origin in IMU/body frame {x,y,z} (m)
    float      var[3];       // observation variance, per axis (m^2/s^2), in body axes for frame 3=Body and in NED for 1=ECEF and 2=NED. Must be non-zero or the observation is discarded.
} ext_aiding_vel_t;
```

- **`timeMs`**: when the measurement was taken, as GNSS time of week or as latency, selected by the `status` time bits. The EKF uses it to align the observation with its delayed-state history. See [Measurement Time](#measurement-time), which applies to all six fused types.
- **`status`**: the coordinate frame of the measurement (see `eExtAidingStatus`), plus the time bits. An observation in a frame its type does not support is rejected. `vel` accepts `ECEF`, `NED`, and `BODY`. `pos` accepts `ECEF`, and `NED` relative to the reference LLA (`refLla` in the flash configuration). The frame of `var` is given below; it is not always the frame of the measurement.
- **`offset`**: the lever arm from the IMU origin to the point of measurement (e.g., the antenna phase center of an external GNSS receiver), expressed in the IMU/body frame. Set to `[0,0,0]` if the source measures at the IMU origin.
- **`var`**: per-axis observation variance. For `ECEF` and `NED` observations it is in NED: {north, east, down}. For a `BODY` velocity it is in body axes: {x, y, z}. Report the source's actual uncertainty: the EKF weights the observation by it, and its outlier (NIS) gate checks the innovation against it. In dynamic environments, inflate the variance to include the error that timestamp uncertainty causes through vehicle motion, in addition to the sensor noise. For a position observation this error is timestamp uncertainty × speed; for a velocity observation it is timestamp uncertainty × acceleration.

!!! important
    Firmware earlier than 3.2 reads `var` in NED for a `BODY` velocity as well. A host that sends body-frame velocity must supply the variance per body axis from firmware 3.2 on. If the three values of `var` are equal, no change is needed.

## Speed

`DID_EXT_AIDING_SPEED` carries a scalar speed with no direction, for example from a wheel-speed sensor or a GNSS-derived ground speed without a velocity vector.

```c
enum eExtAidingSpeedType
{
    EXT_AIDING_SPEED_TYPE_MASK       = 0x0000000F,
    EXT_AIDING_SPEED_TYPE_3D         = 1,  // full 3D velocity magnitude, |v|
    EXT_AIDING_SPEED_TYPE_HORIZONTAL = 2   // horizontal (ground) velocity magnitude only, |v_NE|
};

/** (DID_EXT_AIDING_SPEED) External aiding scalar speed observation. */
typedef struct PACKED
{
    uint32_t   timeMs;       // (ms) Time of measurement: GNSS time of week, or latency before reception (see eExtAidingStatus)
    uint32_t   status;       // Speed type, 1=3D magnitude, 2=horizontal magnitude (see eExtAidingSpeedType)
    float      speed;        // speed (m/s)
    float      var;          // observation variance (m^2/s^2). Must be positive or the observation is discarded.
    float      offset[3];    // point of measurement relative to IMU origin in IMU/body frame {x,y,z} (m)
} ext_aiding_speed_t;
```

## Directional Speed (Airspeed)

`DID_EXT_AIDING_DIR_SPEED` carries a speed measured along a fixed direction in the IMU/body frame. It suits an airspeed (pitot) sensor, which measures flow along the direction it points (typically the body X axis).

```c
/** (DID_EXT_AIDING_DIR_SPEED) External aiding directional speed observation. `direction` is a
 *  unit vector in the IMU/body frame (e.g. [1,0,0] for a forward-pointing airspeed sensor);
 *  `speed` is the velocity component along that direction at the point of measurement. */
typedef struct PACKED
{
    uint32_t   timeMs;       // (ms) Time of measurement: GNSS time of week, or latency before reception (see eExtAidingStatus)
    uint32_t   status;       // time mode of timeMs (see eExtAidingStatus); other bits reserved, set to 0
    float      speed;        // speed along `direction` (m/s)
    float      var;          // observation variance (m^2/s^2). Must be non-zero or the observation is discarded.
    float      offset[3];    // point of measurement relative to IMU origin in IMU/body frame {x,y,z} (m)
    float      direction[3]; // unit vector, in IMU/body frame, along which `speed` is measured
} ext_aiding_dir_speed_t;
```

## Heading

`DID_EXT_AIDING_HEADING` carries a single heading angle, in one of three senses:

```c
enum eExtAidingHeadingType
{
    EXT_AIDING_HEADING_TYPE_MASK     = 0x0000000F,
    EXT_AIDING_HEADING_TYPE_TRUE     = 1, // true heading (body X axis bearing relative to true north)
    EXT_AIDING_HEADING_TYPE_MAGNETIC = 2, // magnetic heading (converted to true using the EKF's declination estimate)
    EXT_AIDING_HEADING_TYPE_COURSE   = 3  // course over ground (direction of travel — not necessarily the same as body heading)
};

/** (DID_EXT_AIDING_HEADING) External aiding heading observation. */
typedef struct PACKED
{
    uint32_t   timeMs;       // (ms) Time of measurement: GNSS time of week, or latency before reception (see eExtAidingStatus)
    uint32_t   status;       // Heading type, 1=true, 2=magnetic, 3=course over ground (see eExtAidingHeadingType)
    float      heading;      // heading (rad), 0 = north, positive clockwise, range [-pi, pi]
    float      var;          // observation variance (rad^2). Must be non-zero or the observation is discarded.
} ext_aiding_heading_t;
```

!!! note
    `TRUE` and `MAGNETIC` heading are treated as an attitude observation: the bearing the vehicle points. `COURSE` (over ground) is treated as a velocity-direction observation: the direction the vehicle moves, which can differ from body heading under sideslip, wind, or current. Use `TRUE` or `MAGNETIC`, not `COURSE`, for a compass.

## Attitude

`DID_EXT_AIDING_ATTITUDE` carries a full 3-axis attitude from a source such as a second INS, with a full 3x3 attitude-error covariance instead of a per-axis variance.

```c
enum eExtAidingAttitudeType
{
    EXT_AIDING_ATTITUDE_TYPE_MASK       = 0x0000000F,
    EXT_AIDING_ATTITUDE_TYPE_EULER      = 1, // att = {roll, pitch, yaw} (rad); att[3] unused
    EXT_AIDING_ATTITUDE_TYPE_QUATERNION = 2  // att = {w, x, y, z}
};

/** (DID_EXT_AIDING_ATTITUDE) External aiding attitude observation. `att` is the body attitude
 *  relative to NED. `var` is the 3x3 attitude-error covariance (row-major), expressed as a
 *  small-angle rotation about the body axes regardless of whether `att` is euler or quaternion. */
typedef struct PACKED
{
    uint32_t   timeMs;       // (ms) Time of measurement: GNSS time of week, or latency before reception (see eExtAidingStatus)
    uint32_t   status;       // Attitude representation, 1=euler, 2=quaternion (see eExtAidingAttitudeType)
    float      att[4];       // attitude relative to NED, interpreted per `status`: euler {roll,pitch,yaw,-} or NED-to-body quaternion {w,x,y,z}
    float      var[9];       // 3x3 row-major attitude-error covariance (rad^2), about the body axes. Must have a non-zero diagonal or the observation is discarded.
} ext_aiding_attitude_t;
```

The Euler angles and quaternion use the same convention as the IMX `DID_INS_1.theta` and `DID_INS_2.qn2b` outputs, so attitude from a second Inertial Sense INS can be passed through unchanged.

## DID_EXT_IMU

`DID_EXT_IMU` carries a raw gyro and accelerometer sample from an external IMU. It uses the SDK `imu_t` struct, the same struct as `DID_IMU`, `DID_IMU_RAW`, and `DID_REFERENCE_IMU`. Unlike the other six types, **it is not currently fused by the EKF**. The DID lets an external IMU be streamed to and logged by the IMX (e.g., for offline analysis), but it has no effect on the navigation solution.

```c
/** (DID_IMU, DID_IMU_RAW, DID_REFERENCE_IMU, DID_EXT_IMU) Single combined Inertial Measurement
 *  Unit (IMU) sample, in body/sensor frame. */
typedef struct PACKED
{
    double      time;    // Time since boot up in seconds. Convert to GPS time of week by adding gps.towOffset
    uint32_t    status;  // IMU status flags (eImuStatus)
    imui_t      I;       // Combined IMU sample: angular rate and acceleration
} imu_t;

/** Single IMU sample: angular rate and acceleration, in the sensor/body frame. */
typedef struct PACKED
{
    float       pqr[3];  // Gyroscope P, Q, R (angular rate about body X, Y, Z) in radians/second
    float       acc[3];  // Acceleration X, Y, Z in meters/second^2, in body frame
} imui_t;
```

Because `DID_EXT_IMU` uses `imu_t`, its `time` field is seconds since boot (the `DID_IMU` convention), not the `timeMs` convention of the other six external aiding types. To convert to GPS time, add `gps.towOffset` as for the other IMU DIDs.

!!! note
    `DID_EXT_IMU` has no relay RMC bit (unlike the six fused types; see [Logging Received Observations](#logging-received-observations)), so it cannot be relayed to another port for logging. Poll or stream it directly from the port it is written to.

## Sending Data to the IMX

All seven DIDs are writable. A host sends an observation to the IMX using the SDK [Set Data](../com-protocol/isb.md#setting-data) method on any connected port, as for any other writable DID. Each write is consumed on arrival, so there is no need to hold a channel open or stream continuously. Send an observation whenever the source has a new one.

For bring-up or quick testing, an observation can be injected directly with the CLTool:

```bash
cltool -c /dev/ttyUSB0 -set "{DID_EXT_AIDING_POS: {status: 1, timeMs: <tow>, pos: [<x>, <y>, <z>], offset: [0,0,0], var: [4.0, 4.0, 9.0]}}"

cltool -c /dev/ttyUSB0 -set "{DID_EXT_AIDING_VEL: {status: 1, timeMs: <tow>, vel: [<vx>, <vy>, <vz>], offset: [0,0,0], var: [0.25, 0.25, 0.25]}}"

cltool -c /dev/ttyUSB0 -set "{DID_EXT_AIDING_SPEED: {status: 1, timeMs: <tow>, speed: <s>, offset: [0,0,0], var: 0.25}}"

cltool -c /dev/ttyUSB0 -set "{DID_EXT_AIDING_DIR_SPEED: {status: 0, timeMs: <tow>, speed: <s>, offset: [0,0,0], direction: [1,0,0], var: 0.25}}"

cltool -c /dev/ttyUSB0 -set "{DID_EXT_AIDING_HEADING: {status: 1, timeMs: <tow>, heading: <rad>, var: 0.01}}"

cltool -c /dev/ttyUSB0 -set "{DID_EXT_AIDING_ATTITUDE: {status: 1, timeMs: <tow>, att: [<roll>,<pitch>,<yaw>,0], var: [0.01,0,0, 0,0.01,0, 0,0,0.01]}}"
```

Without GNSS time, set the latency time bit and give `timeMs` as the age of the measurement in milliseconds. For example, an ECEF velocity measured 20 ms before it was sent (`status` 257 = `0x101`):

```bash
cltool -c /dev/ttyUSB0 -set "{DID_EXT_AIDING_VEL: {status: 257, timeMs: 20, vel: [<vx>, <vy>, <vz>], offset: [0,0,0], var: [0.25, 0.25, 0.25]}}"
```

## Measurement Time

Every fused external aiding message carries `timeMs`, and two bits of its `status` field (`EXT_AIDING_STATUS_TIME_MASK`, bits 8–9) select how it is interpreted. The time bits are above the low-nibble frame and type fields and are combined with them by bitwise OR. For example, `status: 0x101` is a velocity in ECEF with latency timing.

| Time bits                                  | `timeMs` is                                      | Use when |
| ------------------------------------------- | ------------------------------------------------ | -------- |
| `EXT_AIDING_STATUS_TIME_TOW_MS` (`0x000`)   | GNSS time of week the measurement was taken (ms)  | The host has GNSS time |
| `EXT_AIDING_STATUS_TIME_LATENCY` (`0x100`)  | How long before reception it was taken (ms)       | The host has no GNSS time, e.g., before a fix or with no GNSS at all |
| `0x200`, `0x300`                            | Reserved                                          | The observation is discarded |

The time bits default to `0`, so a host that does not set them uses GNSS time of week.

**Latency** is measured back from the IMU time at which the IMX takes up the observation: the first IMX sample after the message is received and parsed. This trails the actual arrival by up to one sample period plus communication-task scheduling. Report latency from the moment of measurement to the moment the message is sent. Transport time over the link is not compensated, so keep the link fast or add its typical delay to `timeMs`.

In either mode, an observation more than 200 ms older than the current IMX IMU time has its age clamped to 200 ms, which reduces its benefit. An observation dated in the future is treated as current. Keep aiding latency well under 200 ms.

## Logging Received Observations

External aiding observations the IMX receives, from a host or from a GPX-1 (see [below](#using-a-gpx-1-as-an-external-aiding-source)), are relayed unmodified to any other port that has the corresponding RMC bit enabled, so the aiding data supplied to the IMX can be logged or inspected on a host PC:

| RMC Bit                          | Relays                     |
| -------------------------------- | -------------------------- |
| `RMC_BITS_EXT_AIDING_POS`        | `DID_EXT_AIDING_POS` |
| `RMC_BITS_EXT_AIDING_VEL`        | `DID_EXT_AIDING_VEL` |
| `RMC_BITS_EXT_AIDING_SPEED`      | `DID_EXT_AIDING_SPEED` |
| `RMC_BITS_EXT_AIDING_DIR_SPEED`  | `DID_EXT_AIDING_DIR_SPEED` |
| `RMC_BITS_EXT_AIDING_HEADING`    | `DID_EXT_AIDING_HEADING` |
| `RMC_BITS_EXT_AIDING_ATTITUDE`   | `DID_EXT_AIDING_ATTITUDE` |

`DID_EXT_IMU` has no RMC bit and is not relayed (see [above](#did_ext_imu)). All six bits above are included in the IMX PPD presets. All seven DIDs appear in the EvalTool **Data Sets** and **Logger** tabs.

!!! note
    These bits control only whether received observations are relayed for logging. They do not affect whether the EKF uses them. The EKF fuses all valid external aiding data it receives on any port, except `DID_EXT_IMU`, which it does not use.

## Using a GPX-1 as an External Aiding Source

The GPX-1 can restate its GNSS1 position and velocity solution as external aiding observations and stream them to a connected IMX. This provides a source for exercising the IMX external aiding path without a separate host integration.

This is enabled per output port with two GRMC bits, set in `DID_GPX_RMC.bits` like any other GPX RMC bit (see [GPX-1 Quick Start](../../getting-started/GPX-1.md)):

| GRMC Bit                   | Emits                |
| -------------------------- | -------------------- |
| `GRMC_BITS_EXT_AIDING_POS`     | `DID_EXT_AIDING_POS` |
| `GRMC_BITS_EXT_AIDING_VEL`     | `DID_EXT_AIDING_VEL` |

Behavior:

- Observations are emitted once per GNSS1 epoch, alongside `DID_GNSS1_POS`. GNSS2 is not supported, because it is the compassing (moving-base) receiver and does not carry a navigation solution.
- The fix must be at least 3D-class (3D, GNSS+dead-reckoning, DGPS, SBAS, or any RTK fix level). 2D, dead-reckoning-only, time-only, and surveyed/reference-position fixes are excluded.
- `var` is derived from the receiver's reported `hAcc`, `vAcc`, and `sAcc`, with a floor of 0.01 m (position) and 0.01 m/s (velocity), so an optimistic or unreported accuracy is never presented as noise-free.
- `offset` is taken from `gnss1AntOffset` in the GPX's flash configuration.
- Observations are timed by GNSS time of week by default. Setting `GPX_SYS_CFG_BITS_EXT_AIDING_LATENCY` (`0x2`) in `DID_GPX_FLASH_CFG.sysCfgBits` times them as latency (`EXT_AIDING_STATUS_TIME_LATENCY`) instead, so the IMX needs no GNSS time to place them: position then reports a fixed 150 ms latency and velocity a fixed 250 ms. The IMX limits latency to 200 ms (see [Measurement Time](#measurement-time)), so velocity observations are placed 200 ms back.

!!! important
    These bits are excluded from `GRMC_PRESET_GPX_IMX`. If the IMX already uses the same GPX-1 as its GNSS receiver, enabling external aiding from it fuses the same solution into the EKF twice. Enable these bits only when the GPX-1 GNSS solution aids an *independent* IMX, or for bench testing the external aiding path.

## Related Change Log Entries

- (IMX/SDK) SN-8317, SN-8318 — `DID_EXT_AIDING_POS`/`DID_EXT_AIDING_VEL` added.
- (GPX-1) SN-8472 — GPX-1 restates its GNSS1 solution as external aiding observations.
- (IMX/EvalTool) SN-8317 — external aiding relay/logging support.
- (IMX/SDK) SN-8318 — `DID_EXT_AIDING_SPEED`/`DID_EXT_AIDING_DIR_SPEED`/`DID_EXT_AIDING_HEADING`/`DID_EXT_AIDING_ATTITUDE`/`DID_EXT_IMU` added.
- (IMX/SDK) SN-8565 — `timeMs` can be given as latency instead of GNSS time of week. `timeOfWeekMs` renamed to `timeMs`, and `eExtAidingFrame` to `eExtAidingStatus`.
- (IMX/SDK) SN-9282 — `DID_EXT_AIDING_VEL.var` is in body axes for a body-frame velocity.

<a href="https://inertialsense.com/"><center>

![Logo](../images/IS_LOGO_BLACK_F03.svg)

</center></a>
