# Dual GNSS RTK Compassing

## Overview

RTK compassing (dual GNSS) determines heading using two GNSS receivers and antennas. It removes the need for magnetometers, which are unreliable near ferrous materials (e.g., steel) and EMI-generating circuits (e.g., electric motors and drivers).

## Heading Accuracy

[//]: # "This comment won't appear in generated output. Source for above plot: google doc "GPS Compass Static Accuracy Testing" tab "Theoretical Accuracy""

The following plot shows the typical heading accuracy under ideal conditions.

![Dual GNSS heading accuracy vs baseline](images/dual_f9p_heading_accuracy_vs_baseline.png)

### Recommended Minimum Baseline

The recommended minimum baseline (distance between the two GNSS antennas) is **0.25 meters** for multi-band GNSS compassing. The solution can operate with shorter baselines but is less robust and more likely to settle in a local minimum that does not converge to the correct heading.

## Antenna Orientation

!!! important
    Both GNSS antennas should be identical and have the same physical orientation (the antenna cable should exit in the same direction on both antennas). This gives the best RF phase center alignment and heading accuracy. The RF phase center is often offset from the physical center of the antenna case.

|                        Mismatch                        |                          Match                          |                          Match                           |
| :----------------------------------------------------: | :-----------------------------------------------------: | :------------------------------------------------------: |
| ![Mismatched antenna orientation](images/dual_gnss_antennas_rel_orientation_bad.png) | ![Matched antenna orientation](images/dual_gnss_antennas_rel_orientation_good.png) | ![Matched antenna orientation](images/dual_gnss_antennas_rel_orientation_good2.png) |

## Rugged GNSS Antenna Ports

![Rugged](../images/uINS_rugged_thumb.jpg)

On the Rugged IMX, the MMCX ports labeled **1** and **2** are the ***GNSS1*** and ***GNSS2*** antenna inputs.

## Dual Antenna Locations

The locations of both GNSS antennas must be specified in `DID_FLASH_CONFIG` to within 1 cm:

```
DID_FLASH_CONFIG.gnss1AntOffset[X,Y,Z]
DID_FLASH_CONFIG.gnss2AntOffset[X,Y,Z]
```

These values are the offset of each GNSS antenna from the IMX [sensor frame](../reference/coordinate_frames.md#sensor-frame) origin, along the sensor frame axes. The sensor frame is defined by `DID_FLASH_CONFIG.sensorConfig`.

![Coordinate frames](../images/coordinate_frames.png)

### Validate GNSS Antenna Offsets

To validate the GNSS antenna offsets, inspect the INS heading (`DID_INS_1.theta[2]`) and verify that it points in the forward direction of the sensor frame (and the platform). The RTK compass heading in `DID_GNSS2_RTK_CMP_REL.baseToRoverHeading` is always the raw heading from the GNSS1 antenna to the GNSS2 antenna and does not depend on the antenna offsets. The INS heading uses the antenna offsets to rotate the RTK compass heading into the sensor frame, so the offsets can be adjusted and re-validated immediately by watching the INS heading.

### Example Antenna Configurations

The following examples show the GNSS antenna offsets for two antenna configurations.

#### Drone

<center>

![Drone Example](images/dual_gnss_antenna_example_drone.svg)

</center>

```
DID_FLASH_CONFIG.gnss1AntOffset[0] =  0.0
DID_FLASH_CONFIG.gnss1AntOffset[1] = -0.3   (negative direction of Y axis)
DID_FLASH_CONFIG.gnss1AntOffset[2] =  0.0

DID_FLASH_CONFIG.gnss2AntOffset[0] =  0.0
DID_FLASH_CONFIG.gnss2AntOffset[1] =  0.3
DID_FLASH_CONFIG.gnss2AntOffset[2] =  0.0
```

#### Automobile

<center>

![dual_gnss_antenna_example_car](images/dual_gnss_antenna_example_car.svg)

</center>

```
DID_FLASH_CONFIG.gnss1AntOffset[0] = -0.5   (negative direction of X axis)
DID_FLASH_CONFIG.gnss1AntOffset[1] =  0.5
DID_FLASH_CONFIG.gnss1AntOffset[2] = -0.5   (negative direction of Z axis, above IMX)

DID_FLASH_CONFIG.gnss2AntOffset[0] = -1.5   (negative direction of X axis)
DID_FLASH_CONFIG.gnss2AntOffset[1] =  0.5
DID_FLASH_CONFIG.gnss2AntOffset[2] = -0.5   (negative direction of Z axis, above IMX)
```

### GNSS Antenna Ports

The following table shows how ports A and B on the Rugged IMX map to GNSS antennas 1 and 2.

| Ports              | Rugged IMX | IMX Module |
| ------------------ | ----------- | --------------------- |
| GNSS 1 antenna port | A           | 1                     |
| GNSS 2 antenna port | B           | 2                     |

## Setup

### Step 1 - Specify Offsets for Both Antennas

See the [Dual Antenna Locations](#dual-antenna-locations) section for a description of the GNSS antenna offsets.

```
DID_FLASH_CONFIG.gnss1AntOffset[0..2] = X, Y, Z
DID_FLASH_CONFIG.gnss2AntOffset[0..2] = X, Y, Z
```

**Using the EvalTool** - select **Data Sets > DID_FLASH_CONFIG** and set `gnss1AntOffset[0..2]` and `gnss2AntOffset[0..2]` to the GNSS antenna offsets.

**Using the CLTool** - run the CLTool with the following option, replacing each `[OFFSET]` with the GNSS antenna offset.

```bash
"-imxFlashCfg=gnss1AntOffset[0]=[OFFSET]|gnss1AntOffset[1]=[OFFSET]|gnss1AntOffset[2]=[OFFSET]|gnss2AntOffset[0]=[OFFSET]|gnss2AntOffset[1]=[OFFSET]|gnss2AntOffset[2]=[OFFSET]"
```

### Step 2 - Enable Dual GNSS

Set the `RTK_CFG_BITS_ROVER_MODE_RTK_COMPASSING` (0x00000004) bit of `RTKCfgBits`.

```c++
DID_FLASH_CONFIG.RTKCfgBits |= RTK_CFG_BITS_ROVER_MODE_RTK_COMPASSING;   // |= 0x00000004
```

**Using the EvalTool** - go to **Settings > RTK > Rover Mode**, set the drop-down menu to **GNSS Compassing**, and click **Apply**.

**Using the CLTool** - run the CLTool with the `-imxFlashCfg=RTKCfgBits=0x4` option to enable dual GNSS.

## RTK Compassing Fix Status

### INS and GNSS Status Flags

The RTK compassing fix status is indicated by the valid bits in the INS and GNSS status flags.

```c++
DID_INS_1.insStatus & INS_STATUS_RTK_COMPASSING_VALID              // INS status - RTK heading is valid and aiding INS heading.
DID_GNSS1_POS.status & GNSS_STATUS_FLAGS_GNSS2_RTK_COMPASS_VALID   // GNSS status - RTK heading is valid and available in DID_GNSS2_RTK_CMP_REL.
```

In the EvalTool INS tab, the RTK-Cmp indicator turns purple when RTK compassing fix is achieved.

<center>

![RTK compassing fix in EvalTool](images/rtk_compassing_fix.png)

</center>

### Progress and Accuracy

The base-to-rover heading accuracy is the estimated error of the base-to-rover (RTK compassing) heading. The ambiguity resolution ratio, `arRatio`, indicates the progress of the solution and ranges from 0 to 999. Values above 3 typically indicate progress toward RTK fix.

```c++
DID_GNSS2_RTK_CMP_REL.baseToRoverHeadingAcc    // (rad) RTK compassing accuracy
DID_GNSS2_RTK_CMP_REL.arRatio                  // Ambiguity resolution ratio
```

The `DID_GNSS2_RTK_CMP_REL` status can be monitored in the EvalTool GNSS tab.

<center>

![RTK compassing status in EvalTool](images/rtk_compassing_status.png)

</center>

## Stationary Application

For stationary RTK compassing applications, the STATIONARY INS dynamic model (`DID_FLASH_CONFIG.dynamicModel = 2`) is recommended to reduce heading noise and drift, both during RTK compassing fix and after loss of fix.  See [INS-GNSS Dynamic Model](../imx/application-config/imu_ins_configuration.md#ins-gnss-dynamic-model) and [Zero Motion Command](../imx/application-config/zero_motion_command.md) for details.  
