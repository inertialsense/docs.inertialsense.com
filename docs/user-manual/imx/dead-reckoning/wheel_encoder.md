# Wheel Encoders

Wheel encoder measurements are fused with the GNSS-INS solution to constrain velocity along the direction of travel. Encoders are optional for [dead reckoning](dead_reckoning.md), but they improve performance when GNSS is degraded or unavailable, because the encoders limit drift along the axis of travel.

## How It Works

The IMX uses the left and right wheel angular rates, together with the vehicle geometry (wheel radius and track width) and the transform from the IMU to the wheel frame, to compute a vehicle velocity measurement. The wheel frame origin is at the center of the non-steering axle.

Wheel encoder data reaches the IMX in one of two ways:

1. A quadrature encoder wired directly to the IMX I/O pins, or to the EVB-2.
2. A host (an external computer or controller connected to an IMX serial port or USB) that reads the encoders and streams `DID_WHEEL_ENCODER` messages to the IMX.

## Hardware Connection

| Product | Quadrature input | Notes |
| ------- | ---------------- | ----- |
| IMX-5 | G5 and G8 pins (`IO_CONFIG_G5G8_QDEC_INPUT` in `DID_FLASH_CONFIG.ioConfig`): G5 is QDEC1-B and G8 is QDEC1-A | One encoder channel pair. |
| IMX-6 | QDEC0.A, QDEC0.B (pins 28, 29) and QDEC1.A, QDEC1.B (pins 31, 32) | Internal pull-up/pull-down; may be left floating if not used. How to select these inputs in `ioConfig`: [TO CONFIRM]. |

Set `WHEEL_CFG_BITS_ENCODER_SOURCE` (0x00000400) in `DID_FLASH_CONFIG.wheelConfig.bits` to 0 when the encoder hardware is on the IMX module, or to 1 when it is on the EVB-2. For the EVB-2, the tick-to-radian conversion factor is set in the EVB configuration (`encoderTickToWheelRad` = ticks per revolution on one channel x gear ratio x 2 pi). [TO CONFIRM that this applies to all EVB-2 versions.]

## Configuration

Wheel encoder fusion is configured in `DID_FLASH_CONFIG.wheelConfig`, which holds the config bits (`bits`), the IMU-to-wheel transform (`transform`), the track width (`track_width`) and the wheel radius (`radius`). The same data is reported in `DID_GROUND_VEHICLE.wheelConfig` [TO CONFIRM how the two relate]. Work through the steps in this order:

1. Set the dynamic model. Set `DID_FLASH_CONFIG.dynamicModel` = 4 (ground vehicle). This is set automatically during Learning Mode.

2. Enter the vehicle geometry. Measure the track width and wheel radius and enter them in `wheelConfig`. [Learning Mode](dead_reckoning.md#learning-mode) normally finds the transform, so enter it manually only if you already know it.

   | Field | Units | Description |
   | ----- | ----- | ----------- |
   | `track_width` | m | Distance between the left and right wheels. |
   | `radius` | m | Estimated wheel radius. [TO CONFIRM whether Learning Mode estimates the radius.] |
   | `transform.e_b2w` | rad | Euler angles of the rotation from the IMU (body) frame to the wheel frame (center of the non-steering axle). |
   | `transform.t_b2w` | m | Translation from the IMU (body) frame to the wheel frame origin, expressed in the body frame. |

3. Select the encoder source and direction. Set `WHEEL_CFG_BITS_ENCODER_SOURCE` for where the encoder hardware is connected (see [Hardware Connection](#hardware-connection)). A wheel turning toward the vehicle's forward direction must report a positive angular rate. If the sign is wrong, set `WHEEL_CFG_BITS_DIRECTION_REVERSE_LEFT` or `WHEEL_CFG_BITS_DIRECTION_REVERSE_RIGHT`.

4. Enable wheel encoder fusion. Set `WHEEL_CFG_BITS_ENABLE_ENCODER` in `wheelConfig.bits`. See the bit definitions below.

## Configuration Bits

The `wheelConfig.bits` field (`DID_FLASH_CONFIG.wheelConfig.bits`) uses the following bits.

| Bit | Value | Description |
| --- | ----- | ----------- |
| `WHEEL_CFG_BITS_ENABLE_ENCODER` | 0x00000002 | Enable wheel encoder fusion with GNSS-INS. |
| `WHEEL_CFG_BITS_ENABLE_CONTROL` | 0x00000004 | Enable wheel-based velocity control. [TO CONFIRM description and use.] |
| `WHEEL_CFG_BITS_DIRECTION_REVERSE_LEFT` | 0x00000100 | Reverse the direction of the left wheel (`omega_l`). |
| `WHEEL_CFG_BITS_DIRECTION_REVERSE_RIGHT` | 0x00000200 | Reverse the direction of the right wheel (`omega_r`). |
| `WHEEL_CFG_BITS_ENCODER_SOURCE` | 0x00000400 | Encoder hardware source: 0 = IMX module, 1 = EVB. |

## Sending Wheel Encoder Data from a Host

If the encoders are not wired to the IMX, a host sends `DID_WHEEL_ENCODER` to the IMX using the [Set Data](../../com-protocol/isb.md#setting-data) method of the SDK. Configure `DID_GROUND_VEHICLE` (transform, track width, radius) before sending.

| Field | Units | Required | Description |
| ----- | ----- | -------- | ----------- |
| `omega_l` | rad/s | Yes | Left wheel angular rate. Positive when the wheel turns toward the forward direction of the vehicle. |
| `omega_r` | rad/s | Yes | Right wheel angular rate. Positive when the wheel turns toward the forward direction of the vehicle. |
| `var_wheel_omega` | rad^2/s^2 | Optional | Velocity noise variance. Default behavior when left zero: [TO CONFIRM]. |
| `var_wheel_theta` | rad^2 | Optional | Angle noise variance. [TO CONFIRM use.] |
| `status` | | Optional | Wheel encoder status bits. [TO CONFIRM definition.] |

Leave the other fields (`timeOfWeek`, `theta_l`, `theta_r`, `wrap_count_l`, `wrap_count_r`) at zero. They are for internal use.

Update rate and latency recommended for the host: [TO CONFIRM].

## Learning Mode

Learning estimates the transform between the IMU and the wheel frame. See [Learning Mode](dead_reckoning.md#learning-mode) for the procedure (EvalTool GV Start and Stop buttons, or `DID_GROUND_VEHICLE.mode` commands 2 Start, 3 Resume, 4 Clear and Start, 5 Stop and Save, 6 Cancel). The status flags in `DID_GROUND_VEHICLE.status` are:

| Flag | Value | Meaning |
| ---- | ----- | ------- |
| `GV_STATUS_LEARNING_ENABLED` | 0x00000001 | Kinematic learning is running. |
| `GV_STATUS_DEAD_RECKONING` | 0x01000000 | Navigation is running without GNSS input. |
| `GV_STATUS_KINEMATIC_CAL_GOOD` | 0x02000000 | Vehicle kinematic parameters agree with GNSS. |
| `GV_STATUS_LEARNING_CONVERGED` | 0x04000000 | Learning has converged. |
| `GV_STATUS_LEARNING_NEEDED` | 0x08000000 | Kinematic learning data is missing. |

## Verifying That Wheel Aiding Is Working

- `INS_STATUS_WHEEL_AIDING_VEL` (0x00000008) in `DID_INS_1.insStatus` is set when velocity is aided by the wheel sensor.
- With wheel aiding and `deadReckoningTimeout` (default 30 s), the INS stays in NAV mode without GNSS while wheel aiding is available. After that time without position, velocity or wheel aiding, it drops to AHRS. A value of 0 means it never times out.
- Drive straight and compare INS velocity with the wheel speed (the average of the left and right wheel angular rates times the wheel radius).

## Disabling Wheel Encoder Fusion

Set `SYS_CFG_BITS_DISABLE_WHEEL_ENCODER_FUSION` (0x00100000) in `DID_FLASH_CONFIG.sysCfgBits`, or clear `WHEEL_CFG_BITS_ENABLE_ENCODER`.

## CBOR Parameter Names

| DID_FLASH_CONFIG field | CBOR name |
| ---------------------- | --------- |
| `WHEEL_CFG_BITS_ENABLE_ENCODER` | `encoder.enabled` |
| `WHEEL_CFG_BITS_ENCODER_SOURCE` | `encoder.source` |
| `WHEEL_CFG_BITS_DIRECTION_REVERSE_LEFT` / `_RIGHT` | `encoder.reverseLeft` / `encoder.reverseRight` |
| `wheelConfig.track_width` | `trackWidthM` |
| `wheelConfig.radius` | `radiusM` |
| `WHEEL_CFG_BITS_ENABLE_CONTROL` | `controlEnabled` |
| `SYS_CFG_BITS_DISABLE_WHEEL_ENCODER_FUSION` (inverted) | `fusion.wheel` |
