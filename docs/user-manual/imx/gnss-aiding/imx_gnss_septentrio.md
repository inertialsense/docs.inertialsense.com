# Septentrio GNSS Aiding IMX

The IMX can be configured for use with Septentrio GNSS receivers such as the mosaic-G5, using either the EvalTool GNSS Settings tab or the IMX `DID_FLASH_CONFIG.ioConfig` and `DID_FLASH_CONFIG.RTKCfgBits` fields.

| GNSS Ports      | Value                                            |
| --------------- | ------------------------------------------------ |
| GNSS Source     | Serial 0, Serial 1, or Serial 2                  |
| GNSS Type       | Septentrio                                       |
| GNSS1 Timepulse | *Disable* or IMX pin connected to Septentrio PPS |
| GNSS2 Timepulse | *Disable*                                        |

| RTK Rover     | Value                          |
| ------------- | ------------------------------ |
| GNSS RTK Mode | Precision Position or Compass  |

| RTK Base                         | Value        |
| -------------------------------- | ------------ |
| Serial Port 0 (Single GNSS only) | GNSS1 - RTCM3 |
| USB Port                         | GNSS1 - RTCM3 |

The following sections describe how to interface and configure the IMX for operation with a Septentrio receiver. See [RTK precision positioning](../../gnss/rtk_positioning_overview.md) and [RTK compassing](../../gnss/rtk_compassing.md) for RTK operating principles.

## Single-Receiver, Dual-Antenna Architecture

The u-blox ZED and the GPX-1 use two independent receivers for dual-antenna RTK compassing, one connected to GNSS1 and one to GNSS2. The Septentrio mosaic-G5 is a **single receiver with two antenna inputs** (Main and Aux1). Configure only GNSS1, with **Source** set to the serial port and **Type** set to **Septentrio**, and leave GNSS2 disabled. Enabling RTK compassing in `RTKCfgBits` makes the IMX put the mosaic-G5 into its internal dual-antenna heading mode.

## IMX Communication with the Septentrio Receiver

The IMX communicates with the Septentrio receiver using its native **SBF (Septentrio Binary Format)** protocol. When a serial port's GNSS Type is set to **Septentrio**, the IMX initializes the receiver automatically:

1. Raises the receiver baud rate from its factory default of 115200 to the IMX operating baud rate of 921600, and switches its own UART to match.
2. Configures the receiver antenna mode: multi-antenna heading mode if RTK compassing is enabled, single-antenna otherwise.
3. Enables SBF output on the port.
4. Streams the position, velocity, satellite-visibility, and dual-antenna measurement messages the IMX needs, at a 500 ms (2 Hz) interval.
5. Configures a 1 Hz PPS output from the receiver.

RTK correction data (RTCM3) received on any IMX serial port is forwarded unmodified to the Septentrio receiver. The IMX withholds corrections until the initialization sequence above has completed.

## Firmware Update

Septentrio GNSS firmware is updated through the IMX fwUpdate protocol, the same mechanism used for IMX application firmware. This differs from u-blox ZED receivers, which are updated through a serial bridge with the vendor tool. Use `cltool -ufpkg <package>` or the EvalTool firmware update dialog. The IMX forwards the update to the Septentrio receiver.
