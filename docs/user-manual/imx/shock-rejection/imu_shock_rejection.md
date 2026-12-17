# IMU Shock Rejection

## Overview

IMU shock detection identifies and mitigates mechanical shock events that corrupt inertial measurement unit (IMU) measurements. Impulse shocks can saturate the sensors and exceed their bandwidth, producing invalid data that would corrupt the AHRS and INS estimates. The system detects, isolates, and rejects these shock-induced disturbances. When a shock is detected, the extended Kalman filter (EKF) is rewound to remove the corrupted measurements.

------------------------------------------------------------------------

## Without Shock Rejection

Without shock rejection, on platforms such as the IMX-5, the attitude solution (roll, pitch, and heading) can deviate from the true value by up to **10 degrees** after a shock.

![Gyro data during shock, without shock rejection](images/20250408_105033_gyro.png)

![Accelerometer data during shock, without shock rejection](images/20250408_105033_accel.png)

![Attitude during shock, without shock rejection](images/20250408_105033_attitude.png)

------------------------------------------------------------------------

## Performance With Shock Rejection

### Shock Rejection Enabled

In the following example, with shock rejection enabled, a large impulse appears on the IMU accelerometer X axis. The true peak magnitude of the shock cannot be measured because the impulse exceeds the sensor bandwidth.

![Accelerometer data during shock, with shock rejection](images/20250613_102443_accel.png)

![Gyro data during shock, with shock rejection](images/20250613_102443_gyro.png)

During the event, the IMU status flags record both sensor saturation and shock detection.

![IMU status flags during shock](images/20250613_102443_imu_status.png)

Because the shock is identified, the attitude estimate (roll, pitch, yaw) is largely unaffected by it.

![Attitude during shock, with shock rejection](images/20250613_102443_attitude.png)

------------------------------------------------------------------------

## How to Enable Shock Rejection

Shock rejection is enabled with the following bits in `DID_FLASH_CONFIG.imuShockOptions`, as defined in the SDK:

- **`IMU_SHOCK_OPTIONS_ENABLE` (0x01):** Enables IMU shock rejection.
- **`IMU_SHOCK_OPTIONS_FAST_RECOVERY` (0x02):** Useful when impulse shocks occur while the platform is rotating. It reduces post-shock integration error and the time for attitude to converge, but can slightly increase the attitude error caused directly by the shock. It is not recommended for platforms that are stationary and not rotating when shocks occur.

## Configuration

Shock rejection can be tuned with the following parameters.

| **Parameter**                      | **Type** | **Units** | **Purpose**                                          | **Typical Range** | **Notes / Impact**                                           |
| ---------------------------------- | -------- | --------- | ---------------------------------------------------- | ----------------- | ------------------------------------------------------------ |
| **imuShockDetectLatencyMs**        | uint8_t  | ms        | EKF rewind window after shock detection              | 10–100 ms         | Larger values protect more history but add navigation latency |
| **imuShockRejectLatchMs**          | uint8_t  | ms        | Time shock rejection remains active after shock ends | 100–500 ms        | Prevents rapid on/off oscillation; ensures stabilization     |
| **imuShockOptions**                | uint8_t  | —         | Bitfield controlling shock detection behavior        | —                 | Enables detection, algorithm selection, EKF rewind behavior  |
| **imuShockDeltaAccHighThreshold**  | uint8_t  | m/s²      | Acceleration difference to trigger shock start       | 2–10 m/s²         | Lower = more sensitive; higher = fewer false positives       |
| **imuShockDeltaAccLowThreshold**   | uint8_t  | m/s²      | Acceleration difference to confirm shock end         | 0.5–5 m/s²        | Must be lower than high threshold for hysteresis             |
| **imuShockDeltaGyroHighThreshold** | uint8_t  | deg/s     | Angular rate difference to trigger shock start       | 5–20 deg/s        | Detects rotational shocks                                    |
| **imuShockDeltaGyroLowThreshold**  | uint8_t  | deg/s     | Angular rate difference to confirm shock end         | 1–10 deg/s        | Lower than high threshold to avoid oscillation               |

## Usage Example

### Configuration for Vehicle Dynamics

``` cpp
config.imuShockDetectLatencyMs = 50;           // 50ms EKF rewind window
config.imuShockRejectLatchMs = 200;            // 200ms latch time after shock end
config.imuShockOptions = 0x01;                 // Enable shock detection
config.imuShockDeltaAccHighThreshold = 5;      // 5 m/s² to trigger
config.imuShockDeltaAccLowThreshold = 2;       // 2 m/s² to confirm end
config.imuShockDeltaGyroHighThreshold = 10;    // 10 deg/s to trigger
config.imuShockDeltaGyroLowThreshold = 4;      // 4 deg/s to confirm end
```

------------------------------------------------------------------------

## Tuning Guidelines

### For Sensitive Applications (e.g., precision navigation)

- Increase `imuShockDetectLatencyMs` to provide better protection
- Lower acceleration/gyroscope thresholds to catch subtle shocks
- Increase the latch time to ensure full stabilization

### For Rugged Environments (e.g., off-road vehicles)

- Consider reducing thresholds further to detect frequent impacts
- Balance latch time against desired responsiveness
- Monitor EKF rewind performance in field testing

### For Minimal Interference

- Increase thresholds to only catch significant shocks
- Decrease the latch time for faster recovery
- Reduce `imuShockDetectLatencyMs` if rewind latency is unacceptable

------------------------------------------------------------------------

## Shock Detection Algorithm

The system detects shocks by monitoring **inter-IMU differences**:

1.  **Shock Start:** When differences exceed either the acceleration OR gyroscope high thresholds
2.  **Active Shock:** Shock rejection remains active for the duration of the shock event
3.  **Shock End:** When ALL differences drop below their respective low thresholds AND the latch timer expires
4.  **EKF Rewind:** The navigation state is rewound by `imuShockDetectLatencyMs` to remove shock-corrupted estimates

------------------------------------------------------------------------

## Performance Considerations

-   **Latency Impact:** EKF rewind introduces latency proportional to `imuShockDetectLatencyMs`
-   **Computational Load:** Shock detection adds minimal overhead (difference calculations and comparisons)
-   **IMU Health:** Requires all 3 IMUs to be operational for reliable shock detection
