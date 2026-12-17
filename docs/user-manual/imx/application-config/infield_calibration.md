# Infield Calibration

*Infield Calibration* provides a method to (1) zero the IMU biases and (2) zero the INS attitude, aligning the INS output frame with the vehicle frame. These steps can be run together or independently.

## Zeroing IMU Bias

Zeroing IMU bias removes permanent offsets in the sensor output that may result from manufacturing or high shock. The system must be completely stationary for accurate bias measurement. The IMU biases stored in flash memory can be viewed in `DID_INFIELD_CAL.imu` when infield calibration is inactive and `DID_INFIELD_CAL.sampleTimeMs` is zero.

### Accelerometer Bias

To correct the accelerometer bias on an axis, that axis must be sampled while measuring full gravity, so only axes sampled while vertical can be corrected. To correct all accelerometer axes, each of the three axes must be sampled while vertical. Each axis can be sampled pointing up, down, or both (for averaging).

### Gyro Bias

All three gyro axes are sampled simultaneously, and the bias is stored in flash memory. The system must be completely stationary for accurate bias measurement, but it does not need to be level.

## Zeroing INS Attitude

The Infield Calibration process can align (level) the INS output frame with the vehicle frame by measuring the X, Y, Z rotations needed to level the sampled orientations. Because it averages raw, bias-corrected accelerations while stationary, it measures attitude with high accuracy.

Rotations cannot be computed about axes that point vertically. For example, a single sample with X and Y horizontal and Z pointing down produces only X and Y rotations; the Z rotation remains zero. To compute all three rotations, the system must be sampled at least twice: once level and once on its side.

Infield calibration is intended for small INS rotations, not larger than 15° per axis. Larger rotations must be set manually. The INS rotation is stored in flash memory in `DID_FLASH_CONFIG.insRotation`.

Because the sampled orientations are averaged, sample only orientations at true 90° multiples of the vehicle frame.

Zeroing the INS attitude assumes that flat, rigid surfaces attached to the IMX can be used to level the system. If the working surface is not level, or for additional precision, take a second sample of each orientation with a ~180° yaw offset to cancel the tilt of the working surface.

If Infield Calibration is not adequate, the INS can be [leveled or aligned manually](imu_ins_configuration.md#manually-aligning-the-ins-after-mounting).

## Infield Calibration Process

The following process improves the IMU calibration accuracy and aligns (levels) the INS to the vehicle frame.

1. **Prepare the leveling surface** - Make sure the system is stable and stationary on a near-level surface, with one of its three axes vertical.

2. **Initialize the mode** - Clear any prior samples and set the calibration mode by setting `DID_INFIELD_CAL.state` to one of the following:

   ```c++
   INFIELD_CAL_STATE_CMD_INIT_ZERO_IMU            = 1, // Zero accel and gyro biases.
   INFIELD_CAL_STATE_CMD_INIT_ZERO_GYRO           = 2, // Zero only gyro  biases.
   INFIELD_CAL_STATE_CMD_INIT_ZERO_ACCEL          = 3, // Zero only accel biases.
   INFIELD_CAL_STATE_CMD_INIT_ZERO_ATTITUDE       = 4, // Zero (level) INS attitude by adjusting INS rotation.
   INFIELD_CAL_STATE_CMD_INIT_ZERO_ATTITUDE_IMU   = 5, // Zero gyro and accel biases.  Zero (level) INS attitude by adjusting INS rotation. 
   INFIELD_CAL_STATE_CMD_INIT_ZERO_ATTITUDE_GYRO  = 6, // Zero only gyro  biases.  Zero (level) INS attitude by adjusting INS rotation. 
   INFIELD_CAL_STATE_CMD_INIT_ZERO_ATTITUDE_ACCEL = 7, // Zero only accel biases.  Zero (level) INS attitude by adjusting INS rotation.
   
   INFIELD_CAL_STATE_CMD_INIT_OPTION_DISABLE_MOTION_DETECT   = 0x00010000, // Bitwise OR this with the above init commands to disable motion detection during sampling (allow for more tolerant sampling).
   INFIELD_CAL_STATE_CMD_INIT_OPTION_DISABLE_REQUIRE_VERTIAL = 0x00020000, // Bitwise OR this with the above init commands to disable vertical alignment requirement for accelerometer bias calibration (allow for more tolerant sampling).
   ```

   Zeroing accelerometer biases requires one of the X, Y, Z axes to be aligned with gravity during sampling. Bit `INFIELD_CAL_STATUS_AXIS_NOT_VERTICAL = 0x10000000` in `DID_INFIELD_CAL.status` is set when no axis is vertical.

   By default, the system must also be stationary during sampling. Bit `INFIELD_CAL_STATUS_MOTION_DETECTED = 0x20000000` in `DID_INFIELD_CAL.status` is set when motion is detected. Motion detection can be disabled to make sampling more tolerant: bitwise OR `INFIELD_CAL_STATE_CMD_INIT_OPTION_DISABLE_MOTION_DETECT = 0x00010000` with the initialization command. For example, the command to initialize *INS alignment with zero IMU bias* with motion detection disabled is:

   ```c++
   (INFIELD_CAL_STATE_CMD_INIT_ZERO_ATTITUDE_IMU | INFIELD_CAL_STATE_CMD_INIT_OPTION_DISABLE_MOTION_DETECT);
   
   0x00010005 = (0x00000005 | 0x00010000); 
   ```

3. **Sample the orientation(s)** - Start sampling each orientation by setting `DID_INFIELD_CAL.state` to `INFIELD_CAL_STATE_CMD_START_SAMPLE = 8`. Sampling takes 5 seconds per orientation and is complete when `DID_INFIELD_CAL.state` changes to `INFIELD_CAL_STATE_READY_FOR_SAMPLING = 50`.

   - **Sample the same orientation with +180° yaw** - If the working surface is not level, take two samples per orientation to cancel the tilt of the surface: rotate the system approximately 180° in yaw (heading) and sample the orientation a second time.
   - **Sample up to six orientations** - Up to six orientations can be sampled (X, Y, Z pointing up and down). Each sample is automatically associated with its vertical axis and direction. All orientations are averaged for both the zero IMU bias and the zero INS attitude.

4. **Store the IMU bias and/or align the INS** - After sampling, set `DID_INFIELD_CAL.state` to `INFIELD_CAL_STATE_CMD_SAVE_AND_FINISH = 9` to process the infield calibration and save it to flash memory. The built-in test (BIT) then runs once to verify the adjusted calibration, and `DID_INFIELD_CAL.state` is set to `INFIELD_CAL_STATE_SAVED_AND_FINISHED`.

### EvalTool or CLTool for Infield Cal

The EvalTool IMU Settings tab provides a user interface to read and write the `DID_INFIELD_CAL` message.

![EvalTool infield calibration](images/evaltool_infield_cal.png)

#### CLTool Infield Cal

The following CLTool command edits the infield calibration (`DID_INFIELD_CAL`).

```bash
cltool -c /dev/ttyS2 -edit DID_INFIELD_CAL
```

Below is an example of the CLTool edit view of the `DID_INFIELD_CAL` message.

```bash
$ Inertial Sense.  Connected.  Press CTRL-C to terminate.  Rx 13657

(94) DID_INFIELD_CAL:      W up, S down
                     0   calData[2].down.dev[1].acc[1]
                     0   calData[2].down.dev[1].acc[2]
                     0   calData[2].down.yaw
                     0   calData[2].up.dev[0].acc[0]
                     0   calData[2].up.dev[0].acc[1]
                     0   calData[2].up.dev[0].acc[2]
                     0   calData[2].up.dev[1].acc[0]
                     0   calData[2].up.dev[1].acc[1]
                     0   calData[2].up.dev[1].acc[2]
                     0   calData[2].up.yaw
          0.0398919582   imu[0].acc[0]
        0.000717461109   imu[0].acc[1]
            9.67872334   imu[0].acc[2]
         0.00583727891   imu[0].pqr[0]
          0.0135380113   imu[0].pqr[1]
        -0.00342554389   imu[0].pqr[2]
          0.0874974579   imu[1].acc[0]
          -0.167159081   imu[1].acc[1]
            9.67817783   imu[1].acc[2]
        -0.00111889921   imu[1].pqr[0]
        -0.00523020467   imu[1].pqr[1]
         0.00455262465   imu[1].pqr[2]
                     0   sampleTimeMs
                    50   state
            0x00B01000 * status
```
