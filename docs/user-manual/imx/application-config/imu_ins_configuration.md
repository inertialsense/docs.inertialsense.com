# IMU INS Configuration

## Translation

The IMX can be mounted and operated in any orientation. It is common to transform the IMX output into the vehicle frame, at a chosen point on the vehicle, for vehicle control and navigation. This is done with the **Sensor Rotation**, **INS Rotation**, and **INS Offset** parameters.

In most applications, the output is transformed to the vehicle frame (X forward, Y right, Z down):

- *Sensor Rotation* provides coarse rotation of the IMU output in multiples of 90°.
- *INS Rotation* provides fine alignment of the INS output.
- *INS Offset* shifts the location of the INS output.

### Coordinate Frame Relationship

The relationship between the hardware frame, sensor frame, and INS output frame is shown below.

![Coordinate frame relationship](../../images/coordinate_frame_relationship.svg)

The **hardware frame** and **sensor frame** are equivalent when the **Sensor Rotation** in `DID_FLASH_CONFIG.sensorConfig` is zero. Their origins are always at the same location; their directions differ by the Sensor Rotation. The **sensor frame** and **INS output frame** are equivalent when `DID_FLASH_CONFIG.insRotation` and `DID_FLASH_CONFIG.insOffset` are zero.

### Sensor Rotation (Hardware Frame to Sensor Frame)

The *Sensor Rotation* rotates the IMU and magnetometer output from the hardware frame to the [sensor frame](../../reference/coordinate_frames.md#sensor-frame) in **multiples of 90°**, using the `SENSOR_CFG_SENSOR_ROTATION_MASK` bits of `DID_FLASH_CONFIG.sensorConfig` as defined in `enum eSensorConfig`. The Sensor Rotation is defined as X, Y, Z rotations about the corresponding axes, applied in the order Z, Y, X. It is recommended for coarse rotations.

### INS Rotation

The *INS Rotation* converts the INS output from the [sensor frame](../../reference/coordinate_frames.md#sensor-frame) to the vehicle frame when the two are not aligned. The INS rotation parameters are `DID_FLASH_CONFIG.insRotation[3]` (X, Y, Z) in radians. They describe the rotation from the sensor frame to the intermediate frame, applied in the order Z, Y, X.

### INS Offset

The *INS Offset* shifts the location of the INS output and is applied after the INS Rotation. It moves the output from the sensor frame origin to any location, often a control or navigation point on the vehicle.

### Manually Aligning the INS After Mounting

!!! note
    - For INS rotations less than 15°, the [Infield Calibration](infield_calibration.md) process can be used instead to measure and align the INS with the vehicle frame automatically.
    - With software release 1.8.4 or newer, use `DID_FLASH_CONFIG.sensorConfig` to rotate the sensor frame in 90° steps to near level before following the steps below.

The following process uses the IMX to measure and correct its mounting angle.

1. Set `DID_FLASH_CONFIG.insRotation` to zero.

2. Place the sensor on the ground at several known orientations and record the INS quaternion output (`DID_INS_2`). The Euler output (`DID_INS_1`) can be used if the pitch is less than 15°. Use the EKF [Zero Motion Command](zero_motion_command.md#zero-motion-command) so that the EKF bias estimates and attitude stabilize quickly before measuring the INS attitude.

3. Compute the difference between each known orientation and the measured INS orientation, and average the differences.

4. Negate the average difference and enter it in `DID_FLASH_CONFIG.insRotation`. This value is in Euler angles; that is acceptable here because the rotation was just converted from quaternion to Euler, and it is converted back to a quaternion onboard for the runtime rotation.

## Infield Calibration

[*Infield Calibration*](infield_calibration.md) provides a method to (1) zero the IMU biases and (2) zero the INS attitude, aligning the INS output frame with the vehicle frame. These steps can be run together or independently.

## IMU Sample and Navigation Periods

The IMU output data rate (ODR) is configured by setting `DID_FLASH_CONFIG.startupImuOdr` to an `eImuOdr` value.  This parameter determines how frequently the IMU is measured and data integrated into the `DID_PIMU` data.  It also sets the bandwidth of the IMU anti-aliasing filter from the ODR.  The IMX-6 LSM6DSV IMUs run in high-accuracy ODR mode at exactly the selected rate.  The sensor sample period, the time between IMU samples, is 1 / ODR.  The firmware processes IMU samples in a task that runs every `DID_SYS_PARAMS.sampleTaskPeriodMs`: 1 ms for rates of 1 kHz and above, handling every sample the IMU produced since the last run, and the sensor sample period below that.  If the sensor sample period would be larger than `DID_FLASH_CONFIG.startupNavDtMs`, the ODR is raised to fit.

| startupImuOdr | eImuOdr             | Rate       | Sensor sample period | Sample task period |
|---------------|---------------------|------------|----------------------|--------------------|
| 0             | `IMU_ODR_DISABLED`  | Disabled   | -                    | -                  |
| 1 (default)   | `IMU_ODR_2000HZ`    | 2 kHz      | 0.5 ms               | 1 ms               |
| 2             | `IMU_ODR_1000HZ`    | 1 kHz      | 1 ms                 | 1 ms               |
| 3             | `IMU_ODR_500HZ`     | 500 Hz     | 2 ms                 | 2 ms               |
| 4             | `IMU_ODR_250HZ`     | 250 Hz     | 4 ms                 | 4 ms               |
| 5             | `IMU_ODR_125HZ`     | 125 Hz     | 8 ms                 | 8 ms               |
| 6             | `IMU_ODR_62_5HZ`    | 62.5 Hz    | 16 ms                | 16 ms              |
| 7             | `IMU_ODR_31_25HZ`   | 31.25 Hz   | 32 ms                | 32 ms              |
| 8             | `IMU_ODR_15_625HZ`  | 15.625 Hz  | 64 ms                | 64 ms              |
| 9             | `IMU_ODR_4000HZ`    | 4 kHz      | 0.25 ms              | 1 ms               |
| 10            | `IMU_ODR_8000HZ`    | 8 kHz      | 0.125 ms             | 1 ms               |

![IMU Chain](../../images/imu_chain.svg)

The preintegrated IMU (PIMU) values, also known as coning and sculling integrals (delta theta, delta velocity), are an anti-aliased moving average of the IMU data. `DID_IMU` is the derivative of `DID_PIMU` over a single integration period.

### IMU Latency

The IMU low-pass filter (LPF) adds latency (delay) to the IMU output signal. The latency is approximately:

$$
\text{IMU latency} \cong \frac{2.197}{\text{LPF bandwidth}}
$$

The default IMU sensor bandwidths (cutoff frequencies) and corresponding signal latencies are:

| Sensor        | Bandwidth | Signal Latency |
| ------------- | -------- | -------------- |
| Gyro          | 539 Hz   | 4.1 ms         |
| Accelerometer | 416 Hz   | 5.3 ms         |

<!-- Note that the IMX INS output timestamp does not account for IMU signal latency.  As a result the INS output timestamp is shifted approximately by the amount IMU latency. -->

### Navigation Update and Output Periods

The navigation filter output period is set with the flash parameter `DID_FLASH_CONFIG.startupNavDtMs`. At IMX startup, this value sets `DID_SYS_PARAMS.navOutputDtMs` and `DID_SYS_PARAMS.navUpdateDtMs`.

The **navigation filter output period** (`DID_SYS_PARAMS.navOutputDtMs`) determines the EKF output data rate, which is the maximum rate of `DID_INS_1`, `DID_INS_2`, and `DID_INS_3`.

The **navigation filter update period** (`DID_SYS_PARAMS.navUpdateDtMs`) controls the EKF update rate and sets the standard integration period for the preintegrated IMU (PIMU) output.  It is adjusted automatically based on `DID_SYS_PARAMS.navOutputDtMs` and the available CPU time.

#### Minimum NAV Output and Update Period (Maximum Data Rate)

The following table lists the minimum output and update periods for the IMX.

| Operation Mode                           | IMX-5 Minimum<br/>Output Period / Update Period | IMX-6 Minimum<br/>Output Period / Update Period             |
| ---------------------------------------- | ------------------------------------------------- | --------------------------------------------------------- |
| INS (GPS enabled)                        | 7 ms (142 Hz) / 14 ms                             | 2 ms (500 Hz) / 4 ms                                      |
| AHRS (GPS disabled)                      | 5 ms (200 Hz) / 10 ms                             | 2 ms (500 Hz) / 4 ms                                      |
| VRS (GPS and <br/>magnetometer disabled) | 4 ms (250 Hz) / 8 ms                              | 2 ms (500 Hz) / 4 ms                                      |

## INS-GNSS Dynamic Model

The `DID_FLASH_CONFIG.dynamicModel` setting describes how the platform moves. The IMX uses it to balance measurement noise rejection against tracking responsiveness in the INS EKF, and it is applied to the GNSS receiver engine(s) as well, where the receiver supports it. A lower-dynamics model rejects more measurement noise but follows fast motion more slowly. A higher-dynamics model tracks motion more responsively but passes more noise.

Select a model that is at least as dynamic as the worst-case motion of your platform. If the platform moves faster or accelerates harder than the selected model allows, navigation accuracy suffers.

### Available Models

| Value | Model | Intended use | EKF behavior |
| ----- | ----- | ------------ | ------------ |
| 0 | Portable | General portable use; default balance of noise rejection and responsiveness | Default balance of noise rejection and responsiveness |
| 2 | Stationary | Stationary, minimal motion expected | Permanent [Zero Motion Command](zero_motion_command.md); reduces EKF drift under stationary conditions |
| 3 | Pedestrian | Walking-speed motion with frequent direction and speed changes | Walking speed, small accelerations and horizontal velocity |
| 4 | Ground vehicle | Wheeled ground vehicle dynamics | Required for [ground vehicle dead reckoning](../dead-reckoning/dead_reckoning.md) (set automatically during Learning Mode) |
| 5 | Marine | Surface marine vessel dynamics | Assumes zero vertical velocity, near sea level |
| 6 | Airborne 1g | Airborne, limited to approximately 1g of acceleration | Aircraft or UAVs with gentle dynamics |
| 7 | Airborne 2g | Airborne, limited to approximately 2g of acceleration | Dynamic motion and lateral slip |
| 8 | Airborne 4g | Airborne, limited to approximately 4g of acceleration | Highly dynamic: aerobatic, rocketry, high-g UAVs. Default setting; best performance in most applications |
| 9 | Wrist | Wrist-worn device dynamics | Filters out arm-swing motion |
| 10 | Indoor | Indoor pedestrian or robot use with minimal GNSS visibility | Reduced GNSS signal |

### Choosing a Model

| Application | Suggested model | Notes |
| ----------- | --------------- | ----- |
| Static installation, RTK compassing on a fixed platform | 2 (Stationary) | Reduces heading noise and drift. See [RTK Compassing](../../gnss/rtk_compassing.md). |
| Wheeled ground vehicle, dead reckoning | 4 (Ground vehicle) | Required for dead reckoning |
| Boat or surface vessel | 5 (Marine) | Marine motion |
| Aircraft, UAV, general | 8 (Airborne 4g), or 6 or 7 for gentler flight | Lower models reject more noise but follow aggressive maneuvers more slowly |
| Handheld, wearable, pedestrian | 0, 3 or 9 | Low accelerations and horizontal velocity |
| Indoors or poor GNSS visibility | 10 (Indoor) | GNSS coverage limited |
| Platform on a stabilized gimbal or other low-motion mount | Select for the sensor's actual motion | Use 2 (Stationary) only when the sensor has no translation or rotation; stabilization alone does not satisfy the [Zero Motion Command](zero_motion_command.md) requirement. |

### Setting the Model

Set `DID_FLASH_CONFIG.dynamicModel` in the EvalTool or with the CLTool, for example:

```bash
cltool -c COM5 -set "{DID_FLASH_CONFIG: {dynamicModel: 8}}"
```

The INS EKF applies a new `dynamicModel` immediately. The GNSS receivers read it only when they are initialized, so reset the system after changing it. On a GPX-1, a change restarts the RTK engine and sets `HDW_STATUS_SYSTEM_RESET_REQUIRED`.

### Notes

- Model 10 (Indoor) is defined in `eDynamicModel` in `data_sets.h`. Some field descriptions list only models 0 and 2 to 9.
- On a unit with a magnetometer, magnetometer fusion also affects heading drift. See [Disable Magnetometer and Barometer Updates](#disable-magnetometer-and-barometer-updates).
- The altitude, speed, and position-jump limits of each receiver mode are set by the receiver manufacturer. See the manufacturer's documentation for your receiver.

## Disable Magnetometer and Barometer Updates

Magnetometer and barometer updates (fusion) into the INS and AHRS Kalman filter can be disabled by setting the following bits in `DID_FLASH_CONFIG.sysCfgBits`.

| Bit Name                                 | Bit Value  | Description                          |
| ---------------------------------------- | ---------- | ------------------------------------ |
| SYS_CFG_BITS_DISABLE_MAGNETOMETER_FUSION | 0x00001000 | Disable magnetometer fusion into EKF |
| SYS_CFG_BITS_DISABLE_BAROMETER_FUSION    | 0x00002000 | Disable barometer fusion into EKF    |

These settings can also be changed in the EvalTool General Settings tab.

<center>

![EvalTool general settings](../../images/evaltool_general_settings2.png)

</center>

## Disable Zero Velocity Updates

Zero velocity updates (ZUPT) rely on GPS and/or wheel encoder data. When ZUPT is enabled, it acts as a virtual velocity sensor reporting zero velocity. Because GPS data is updated at 5 Hz and it takes a few samples to detect motion after a stationary period, ZUPT can briefly conflict with the GPS velocity when motion starts, causing a slight lag or deviation when starting to move while rotating. If this lag is a problem, ZUPT may be disabled; otherwise it should remain enabled (the default). It can be disabled with `DID_FLASH_CONFIG.sysCfgBits` or in the EvalTool General Settings tab.

## Disable Zero Angular Rate Updates

Zero angular rate updates (ZARU) rely on IMU (gyro) data, or on wheel encoder data when available. When angular motion is very slow and no wheel encoders are available, zero angular rate may be detected incorrectly, causing gyro bias estimation errors. Disabling ZARU can help in applications with slow rotation rates (below approximately 3 deg/s). Do not disable ZARU when there is no rotation or the rotation is faster. It can be disabled with `DID_FLASH_CONFIG.sysCfgBits` or in the EvalTool General Settings tab.
