# IMU INS Configuration

## Translation

The IMX can be mounted and operated in any arbitrary orientation.  It is often desirable and conventional to translate the IMX output so that it is translated into the vehicle frame located at certain point for control and navigation of the vehicle.  This is done using the ***Sensor Rotation***, ***INS Rotation***, and ***INS Offset*** parameters.  

In most common applications, output is translated to the vehicle frame (X to the front, Y to the right, and Z down): 

- *Sensor Rotation* provides gross rotation of the IMU output in multiples of 90°.
- *INS Rotation* provides small angle alignment of the INS output.   
- *INS Offset* shifts the location from the INS output.

### Coordinate Frame Relationship

The relationship between the Hardware Frame, Sensor Frame, and INS Output Frame are as follows.  

![](../../images/coordinate_frame_relationship.svg)

The ***Hardware Frame*** and ***Sensor Frame*** are equivalent when the ***Sensor Rotation*** in `DID_FLASH_CONFIG.sensorConfig` is zero.  The ***Hardware Frame origin*** and ***Sensor Frame origin*** are always at the same location and may differ in direction according to the ***Sensor Rotation*** in `DID_FLASH_CONFIG.sensorConfig`.  The ***Sensor Frame*** and ***INS output Frame*** are equivalent when the `DID_FLASH_CONFIG.insRotation` and `DID_FLASH_CONFIG.insOffset` are zero.  

### Sensor Rotation (Hardware Frame to Sensor Frame)

The *Sensor Rotation* is used to rotate the IMU and magnetometer output from the hardware frame to the [sensor frame](../../reference/coordinate_frames.md#sensor-frame) by **multiples of 90°**.  This is done using the `SENSOR_CFG_SENSOR_ROTATION_MASK` bits of the `DID_FLASH_CONFIG.sensorConfig` as defined in `enum eSensorConfig`.  The Sensor Rotation is defined in X,Y,Z rotations about the corresponding axes and applied in the order of Z,Y,X.  This rotation is recommended for gross rotations.   

### INS Rotation

The *INS rotation* is used to convert the INS output from the [sensor frame](../../reference/coordinate_frames.md#sensor-frame) to the vehicle frame.  This is useful if the sensor frame and vehicle frame are not aligned.  The actual INS rotation parameters are `DID_FLASH_CONFIG.insRotation[3]` (X, Y, Z) in radians.  The *INS rotation* values describe the rotation from the INS sensor frame to the intermediate frame in order of Z, Y, X.     

### INS Offset

The *INS offset* is used to shift the location of the INS output and is applied following the INS Rotation.  This offset can be used to move the IMX location from the origin of the sensor frame to any arbitrary location, often a control navigation point on the vehicle. 

### Manually Aligning the INS After Mounting  

**NOTE for use:** 

- The [Infield Calibration](infield_calibration.md) process can be used instead of this process to automatically measure and align the INS with the vehicle frame for INS rotations less than 15°.
- If using software release 1.8.4 or newer, we recommend using the `DID_FLASH_CONFIG.sensorConfig` to rotate the sensor frame by 90° to near level before following the steps below.

The following process uses the IMX to measure and correct for the IMX mounting angle. 

1. Set `DID_FLASH_CONFIG.insRotation` to zero. 

2. Set the sensor on the ground at various known orientations and record the INS quaternion output (DID_INS_2).  Using the Euler output (DID_INS_1) can be used if the pitch is less than 15°.  It is recommended to use the EKF [Zero Motion Command](zero_motion_command.md#zero-motion-command) to ensure the EKF bias estimation and attitude have stabilized quickly before measuring the INS attitude.

3. Find the difference between the known orientations and the measured INS orientations and average these differences together.

4. Negate this average difference and enter that into the `DID_FLASH_CONFIG.insRotation`. This value is in Euler, however it is OK for this step as this rotation should have just been converted from quaternion to Euler and will be converted back to quaternion on-board for the runtime rotation.

## Infield Calibration

The [*Infield Calibration*](infield_calibration.md) provides a method to 1.) zero IMU biases and 2.) zero INS attitude to align the INS output frame with the vehicle frame.  These steps can be run together or independently.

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

The preintegrated IMU (PIMU) a.k.a. Coning and Sculling (delta theta, delta velocity) integrals serve as an anti-aliased moving average of the IMU value.  The `DID_IMU`  is the derivative of the `DID_PIMU` value over a single integration period.

### IMU Latency

The IMU low-pass filter (LPF) adds latency (delay) to the signal in the IMU output.  This latency can be expressed as: 

$$
IMU Latency \cong \frac{2.197}{LPF bandwidth}
$$

The default IMU sensor bandwidths (cutoff frequencies) and corresponding signal latencies are:

| Sensor        | Bandwidth | Signal Latency |
| ------------- | -------- | -------------- |
| Gyro          | 539 Hz   | 4.1 ms         |
| Accelerometer | 416 Hz   | 5.3 ms         |

<!-- Note that the IMX INS output timestamp does not account for IMU signal latency.  As a result the INS output timestamp is shifted approximately by the amount IMU latency. -->

### Navigation Update and Output Periods

The navigation filter output period should be set using the flash parameter `DID_FLASH_CONFIG.startupNavDtMs`.  This value sets the `DID_SYS_PARAMS.navOutputDtMs` and `DID_SYS_PARAMS.navUpdateDtMs` during startup of the IMX.

The **navigation filter output period** (`DID_SYS_PARAMS.navOutputDtMs`) determines the EKF output data rate, the maximum rate for messages DID_INS_1, DID_INS_2, and DID_INS_3.

The **navigation filter update period** (`DID_SYS_PARAMS.navUpdateDtMs`) controls the EKF update rate and sets the standard integration period for the preintegrated IMU (PIMU) output.  This parameter is automatically adjusted based on the value of `DID_SYS_PARAMS.navOutputDtMs` and the amount of CPU available.

#### Minimum NAV Output and Update Period (Maximum Data Rate)

The following table lists the output and update period minimum limits for the IMX. 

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
| Aircraft, UAV, general | 8 (Airborne 4g), or 6 or 7 for gentler flight | Difference in EKF behavior between 6, 7 and 8: |
| Handheld, wearable, pedestrian | 0, 3 or 9 | Low accelerations and horizontal velocity |
| Indoors or poor GNSS visibility | 10 (Indoor) | GNSS coverage limited |
| Platform on a stabilized gimbal or other low-motion mount | Select for the sensor's actual motion | Use 2 (Stationary) only when the sensor has no translation or rotation; stabilization alone does not satisfy the [Zero Motion Command](zero_motion_command.md) requirement. |

### Setting the Model

Set `DID_FLASH_CONFIG.dynamicModel` in the EvalTool or with cltool, for example:

```
cltool -c COM5 -set "{DID_FLASH_CONFIG: {dynamicModel: 8}}"
```

Whether the change takes effect immediately or after a reset: [TO CONFIRM].

### Notes

- Model 10 is defined in `eDynamicModel` in data_sets.h, but some DID descriptions list only 0 and 2 to 9.
- On a unit with a magnetometer, magnetometer fusion also affects heading drift. See [Disable Magnetometer and Barometer Updates](#disable-magnetometer-and-barometer-updates).
- Altitude, speed and position-jump limits of each receiver mode are set by the receiver manufacturer. See the manufacturer's documentation for your receiver.

## Disable Magnetometer and Barometer Updates

Magnetometer and barometer updates (fusion) into the INS and AHRS filter (Kalman filter) can be disabled by setting the following bits in `DID_FLASH_CONFIG.sysCfgBits`.

| Bit Name                                 | Bit Value  | Description                          |
| ---------------------------------------- | ---------- | ------------------------------------ |
| SYS_CFG_BITS_DISABLE_MAGNETOMETER_FUSION | 0x00001000 | Disable magnetometer fusion into EKF |
| SYS_CFG_BITS_DISABLE_BAROMETER_FUSION    | 0x00002000 | Disable barometer fusion into EKF    |

These settings can be disabled using the General Settings tab of the EvalTool.

<center>

![evaltool_general_settings](../../images/evaltool_general_settings2.png)

</center>

## Disable Zero Velocity Updates

Zero velocity updates (ZUPT) rely on GPS and/or wheel encoder data. In some cases there can be a slight lag/deviation when starting motion while simultaneously rotating. This is because GPS data is updated at 5 Hz and it takes a few samples to detect motion after a period of no motion. When ZUPT is enabled, it acts as a virtual velocity sensor telling the system that its velocity is zero. It may conflict briefly with GPS velocity observation when starting motion. If a slight lag at the beginning of motion is an issue, ZUPT may be disabled. Generally it should be enabled (Default). It can be disabled using `DID_FLASH_CONFIG.sysCfgBits` or using the General Settings tab of the EvalTool.

## Disable Zero Angular Rate Updates

Zero angular rate updates (ZARU) rely on analysis of either IMU (gyro) data or wheel encoders when available. When angular motion is very slow and no wheel encoders are available a zero angular rate may be mistakenly detected, which will lead to gyro bias estimation errors. In these cases it can be beneficial  to disable ZARU if the applications has slow rotation rates (approximately below 3 deg/s). It is not encouraged to disable ZARU if there is no rotation or faster rotation. It can be disabled using `DID_FLASH_CONFIG.sysCfgBits` or using the General Settings tab of the EvalTool.
