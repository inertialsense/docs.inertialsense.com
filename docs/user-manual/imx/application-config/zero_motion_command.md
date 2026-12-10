# Zero Motion Command

The *Zero Motion Command* is user-initiated and informs the EKF that the system is stationary on the ground. It aids IMU bias estimation, which can reduce drift in the INS attitude. It acts as a virtual velocity and angular rate sensor, providing zero velocity and zero angular rate observations for two seconds after the command is received. The Zero Motion Command is useful for:

- Overriding incorrect GPS motion caused by a weak GPS signal.
- Speeding up gyro bias convergence when there is no GPS signal.

In normal AHRS mode (stationary, with or without GPS), the EKF estimates only the IMU gyro biases. Setting `DID_FLASH_CONFIG.dynamicModel = DYNAMIC_MODEL_STATIONARY (2)` is equivalent to continually issuing the zero motion command.

To use the *Zero Motion Command*:

1. Make sure the system is stationary on the ground.
2. Send the *Zero Motion Command* once, or continuously while the system is stationary, using the *Zero Motion* button in the EvalTool General Settings tab or the [DID_SYS_CMD](../../com-protocol/DID-descriptions.md#did_sys_cmd) binary message.
3. After sending the *Zero Motion Command*, wait for the [INS_STATUS_STATIONARY_MODE](../../com-protocol/DID-descriptions.md#ins-status-flags) status bit to clear in [DID_INS_x.insStatus](../../com-protocol/DID-descriptions.md#did_ins_1) before moving the system. This flag takes about 2 seconds to clear following the last *Zero Motion Command*.

Applying the command more than once can further improve IMU bias estimation.

!!! warning
    Issuing the *Zero Motion Command* while the system is moving causes incorrect IMU bias estimates and poor INS performance. Make sure the system is stationary when using the *Zero Motion Command*.
