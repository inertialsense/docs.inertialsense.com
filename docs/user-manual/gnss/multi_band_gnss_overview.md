# Multi-band GNSS

## Advantages

Multi-band (multi-frequency) GNSS improves accuracy by reducing errors caused by multipath and atmospheric distortion. Compared to traditional single-band GNSS, dual-band GNSS reduces average position error (circular error probable, CEP) by about a factor of two. Benefits of multi-band GNSS receivers such as the u-blox ZED-F9P or the Inertial Sense GPX-1 include:

- Concurrent reception of GPS, GLONASS, Galileo, and BeiDou for better coverage.
- Faster convergence (GPS time to fix).
- More reliable, robust performance.
- ~2x reduction in average position error (CEP).
- Centimeter-level RTK position accuracy.
- Small, energy-efficient module.
- Easy integration of RTK for fast time-to-market.

## Overview

The IMX (GPS-INS) can interface with external multi-band GNSS receivers to improve the precision of the EKF solution. The supported message protocols are u-blox binary, Septentrio binary, and NMEA. The GPS settings are listed below. They are accessible in the EvalTool GPS Settings tab and in `DID_FLASH_CONFIG.ioConfig` and `DID_FLASH_CONFIG.RTKCfgBits`.

| Setting        | Value                                                        |
| -------------- | ------------------------------------------------------------ |
| GPS Source     | Serial port of the GNSS (serial 0 or 1)                      |
| GPS Type       | GNSS model or protocol (ublox M8, ublox F9, Septentrio, Inertial Sense, or NMEA)         |
| GPS RTK        | *Position* for GPX-1 L1/L5 RTK precision positioning<br/>*Compass* for GPX-1 L1/L5 RTK Dual GNSS heading<br/>*F9 Position* for ZED-F9P multi-frequency RTK precision positioning<br/>*F9 Compass* for ZED-F9P multi-frequency Dual GNSS heading |
| GPS1 Timepulse | Source of the GNSS PPS time synchronization (u-blox GPS type only). |

Refer to the Hardware section of this manual for serial port pinouts.

### Dual GNSS Heading Accuracy

When operating a system equipped with **dual multi-band GNSS receivers**—such as the **RUG-3-IMX-5-DUAL**—in moving-baseline RTK mode (RTK compassing), the resulting **baseline error** is determined by two primary components:

1. Receiver measurement noise, and  
2. RTK solution error, which reflects satellite geometry, signal quality, and residual correction errors.

These error sources combine to define the achievable accuracy of the baseline vector and, consequently, the system’s **heading accuracy**. The following plot shows the expected heading performance under ideal GNSS conditions.

![Dual GNSS heading accuracy vs baseline](./images/dual_f9p_heading_accuracy_vs_baseline.png)

### Single GNSS RTK Positioning with LiDAR

RTK base messages (RTCM3) supplied to any IMX serial port are forwarded to the GPX-1 for RTK positioning. The RTK position is used in the IMX EKF solution. The IMX can be configured to output NMEA messages such as GPGGA or GPRMC on any serial port.

<center>

![RTK positioning connection diagram](images/F9P_Positioning_Connection_Diagram.svg)

</center>

### Dual GNSS RTK Positioning and RTK Compassing

RTK base messages (RTCM3) supplied to any IMX serial port are forwarded to GPS1 for RTK positioning. RTK moving-base messages from GPS1 are forwarded to GPS2 for RTK compassing. The RTK position from GPS1 and the RTK compassing heading from GPS2 are used in the IMX EKF solution.

<center>

![Dual GNSS RTK positioning and compassing connection diagram](images/Dual_GNSS_Compassing_Connection_Diagram.svg)

</center>