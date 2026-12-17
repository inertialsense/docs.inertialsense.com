# u-blox GNSS Aiding IMX

The IMX can be configured for use with u-blox GNSS receivers, such as the ZED-X20 and ZED-F9P, using either the EvalTool GNSS Settings tab or the IMX `DID_FLASH_CONFIG.ioConfig` and `DID_FLASH_CONFIG.RTKCfgBits` fields.

| GNSS Ports      | Value                                     |
| --------------- | ----------------------------------------- |
| GNSS Source     | Serial 0, Serial 1, or Serial 2           |
| GNSS Type       | ublox                                     |
| GNSS1 Timepulse | *Disable* or IMX pin connected to 1st ZED PPS |
| GNSS2 Timepulse | *Disable* or IMX pin connected to 2nd ZED PPS |

| RTK Rover     | Value                         |
| ------------- | ----------------------------- |
| GNSS RTK Mode | Precision Position or Compass |

| RTK Base                         | Value         |
| -------------------------------- | ------------- |
| Serial Port 0 (Single GNSS only) | GNSS1 - RTCM3 |
| USB Port                         | GNSS1 - RTCM3 |

The following sections describe how to interface and configure the IMX for operation with a ZED receiver. See [RTK precision positioning](../../gnss/rtk_positioning_overview.md) and [RTK compassing](../../gnss/rtk_compassing.md) for RTK operating principles.

### Rugged-3

![Rugged INS](../../images/rugged2.png)

The Rugged-3 INS contains one or two onboard ZED receivers that support RTK positioning and compassing. GNSS1 and GNSS2 are connected to IMX serial ports 1 and 0, respectively.

#### Single GNSS Settings

Use the following IMX settings with the Rugged-3-G1 (single GNSS receiver). Apply them using either the EvalTool GNSS Settings tab or the IMX `DID_FLASH_CONFIG.ioConfig` and `DID_FLASH_CONFIG.RTKCfgBits` fields.

##### GNSS Ports

Set the GNSS1 source to **Serial 1** and the type to **ublox**.

![EvalTool single GNSS port settings](../../gnss/images/evaltool_gps_f9p_ports_rugged2.png)

| DID_FLASH_CONFIG            | Value      |
| --------------------------- | ---------- |
| ioConfig (firmware ≥ 1.8.5) | 0x0244a040 |

##### RTK Rover

Enable RTK rover mode by selecting **ZED Precision Position**.

![EvalTool RTK rover setting](../../gnss/images/evaltool_gps_f9p_rover.png)

| DID_FLASH_CONFIG | Value      |
| ---------------- | ---------- |
| RTKCfgBits       | 0x00000002 |

##### RTK Base

To configure a system as an RTK base, disable the RTK rover by setting the GNSS1 and GNSS2 RTK Mode to **OFF**, and select the correction output port on the IMX.

![EvalTool RTK base settings](../../gnss/images/evaltool_gps_dual_f9p_base.png)

| DID_FLASH_CONFIG | Value      |
| ---------------- | ---------- |
| RTKCfgBits       | 0x00000900 |

#### Dual GNSS Settings

Use the following IMX settings with the Rugged-3-G2 (dual GNSS receivers). Apply them using either the EvalTool GNSS Settings tab or the IMX `DID_FLASH_CONFIG.ioConfig` and `DID_FLASH_CONFIG.RTKCfgBits` fields.

##### GNSS Ports

Set the GNSS1 and GNSS2 sources to **Serial 1** and **Serial 0**, the serial ports the ZED receivers are connected to, and set both types to **ublox**.

![EvalTool dual GNSS port settings](../../gnss/images/evaltool_gps_dual_f9p_ports_rugged2.png)

| DID_FLASH_CONFIG            | Value      |
| --------------------------- | ---------- |
| ioConfig (firmware ≥ 1.8.5) | 0x025ca040 |

##### RTK Rover

Enable RTK rover mode by selecting **Precision Position External**. **GNSS1** is used for **Precision Position External** and **GNSS2** for **ZED Compass**. Either or both can be enabled.

![EvalTool dual GNSS RTK rover settings](../../gnss/images/evaltool_gps_dual_f9p_rover.png)

| DID_FLASH_CONFIG | Value      |
| ---------------- | ---------- |
| RTKCfgBits       | 0x00000006 |

##### RTK Base

To configure a system as an RTK base, skip the RTK rover settings and select the correction output port on the IMX. IMX serial ports 0 and 1 are occupied by the dual ZED receivers and are not available for correction output.

![EvalTool RTK base settings](../../gnss/images/evaltool_gps_dual_f9p_base.png)

| DID_FLASH_CONFIG | Value      |
| ---------------- | ---------- |
| RTKCfgBits       | 0x00000900 |

### Rugged-1 to ZED

![ZED to Rugged](../../gnss/images/zed_f9p_interface_rugged.png)

A +3.3 V or +5 V supply is needed to power the ZED when using the Rugged-1. A USB +5 V supply can be used if available. The Rugged-1 must be configured for Serial Port 1 TTL voltage. See the hardware configuration for [Rugged v1.0](../../hardware/rugged1.md#ser1-ttl) or [Rugged v1.1](../../hardware/rugged1.md#rugged-v11-dipswitch-config) for details.

#### Settings

See the [single GNSS settings](#single-gnss-settings).

## EVB-2 to ZED Interface

Use the following wiring when connecting a single ZED receiver to the EVB-2. GNSS1 is typically routed to serial port 1 and provides PPS to the IMX.

![ZED to EVB-2](../../gnss/images/zed_f9p_interface_evb2.png)

## EVB-2 to Dual ZED Interface

For dual-receiver RTK compassing setups, connect GNSS1 and GNSS2 as shown below. Verify that both receivers share the same reference clock and PPS to maintain synchronization.

![Dual ZED to EVB-2](../../gnss/images/zed_f9p_dual_interface_evb2.png)

## RTCM Messages

In RTK mode, the ZED requires RTCM version 3 messages that support DGNSS according to RTCM 10403.3.

### ZED Rover Messages

The ZED operating in RTK rover mode can decode the following RTCM 3.3 messages.

| Message Type | Description                          |
| ------------ | ------------------------------------ |
| RTCM 1001 | L1-only GPS RTK observables |
| RTCM 1002 | Extended L1-only GPS RTK observables |
| RTCM 1003 | L1/L2 GPS RTK observables |
| RTCM 1004 | Extended L1/L2 GPS RTK observables |
| RTCM 1005 | Stationary RTK reference station ARP |
| RTCM 1006 | Stationary RTK reference station ARP with antenna height |
| RTCM 1007 | Antenna descriptor |
| RTCM 1009 | L1-only GLONASS RTK observables |
| RTCM 1010 | Extended L1-only GLONASS RTK observables |
| RTCM 1011 | L1/L2 GLONASS RTK observables |
| RTCM 1012 | Extended L1/L2 GLONASS RTK observables |
| RTCM 1033 | Receiver and antenna description |
| RTCM 1074 | GPS MSM4 |
| RTCM 1075 | GPS MSM5 |
| RTCM 1077 | GPS MSM7 |
| RTCM 1084 | GLONASS MSM4 |
| RTCM 1085 | GLONASS MSM5 |
| RTCM 1087 | GLONASS MSM7 |
| RTCM 1094 | Galileo MSM4 |
| RTCM 1095 | Galileo MSM5 |
| RTCM 1097 | Galileo MSM7 |
| RTCM 1124 | BeiDou MSM4 |
| RTCM 1125 | BeiDou MSM5 |
| RTCM 1127 | BeiDou MSM7 |
| RTCM 1230 | GLONASS code-phase biases |
| RTCM 4072.0 | Reference station PVT (u-blox proprietary RTCM message) |

### ZED Base Output Messages

The ZED operating in RTK base mode generates the following RTCM 3.3 output messages for each enabled satellite constellation. See [Constellation Selection](../../gnss/gnss_constellations.md#constellation-selection) for information on enabling and disabling satellite constellations.

| Message Type | Period (s) | Description                          |
| ------------ | ---------- | ------------------------------------ |
| RTCM 1005 | 2            | Stationary RTK reference station ARP |
| RTCM 1074 | 0.4          | GPS MSM4                             |
| RTCM 1077 | 0.4          | GPS MSM7                             |
| RTCM 1084 | 0.4          | GLONASS MSM4                         |
| RTCM 1087 | 0.4          | GLONASS MSM7                         |
| RTCM 1094 | 0.4          | Galileo MSM4                         |
| RTCM 1097 | 0.4          | Galileo MSM7                         |
| RTCM 1124 | 0.4          | BeiDou MSM4 |
| RTCM 1127 | 0.4 | BeiDou MSM7 |
| RTCM 1230 | 2            | GLONASS code-phase biases            |

### NTRIP Messages

The NTRIP server must provide the necessary subset of the [RTCM3 messages](#zed-rover-messages) supported by the ZED. See the [NTRIP](../../gnss/rtk_ntrip.md) page for an overview of NTRIP.

## ZED Firmware Update

This section describes how to view the GNSS firmware version and update the u-blox ZED firmware through the IMX.

### GNSS Firmware Version

The GNSS firmware version is reported in the `DID_GNSS1_VERSION` and `DID_GNSS2_VERSION` messages.

![GNSS Version](../../gnss/images/gps_version.png)

### Firmware Update

The following steps describe how to update the u-blox ZED firmware using the u-blox u-center application. u-center and the firmware binary can be downloaded from the u-blox [ZED documentation and resources webpage](https://www.u-blox.com/en/product/zed-f9p-module).

1. **Enable IMX serial bypass.** Send the system command (`DID_SYS_CMD`) `SYS_CMD_ENABLE_SERIAL_PORT_BRIDGE_USB_TO_GPS1` or `SYS_CMD_ENABLE_SERIAL_PORT_BRIDGE_USB_TO_GPS2` to enable serial bypass on the IMX. This creates a direct connection between the current IMX serial port and the GNSS receiver. In the EvalTool, use the Factory Options dialog in the Settings > General tab.<br/><center>![EvalTool factory options](../../gnss/images/gnss_serial_bypass.png)</center><br/>

2. **Update using u-center.** With IMX serial bypass enabled, u-center can connect directly to the ZED GNSS receiver. Use the following steps in u-center:

   - Open the serial port at 921600 baud.

   - Select Tools > Firmware Update and specify the u-blox firmware file (e.g., `UBX_F9_100_HPG132...bin`).

   - Enable "Use this baudrate for update" and set it to 921600.

   - Disable "Enter safeboot before update".

   - Enable "Send training sequence".

   - Start the firmware update by pressing the green **GO** button in the bottom left corner of the Firmware Update Utility dialog.

     ![u-center firmware update](../../gnss/images/ucenter_firmware_update.png)

   - Power cycle the IMX.

## Multi-Band GNSS Components

The following ZED GNSS receivers and compatible antennas work well for multi-band GNSS installations.

| Item                                                     | Supplier#                                                    | Description                                                  |
| -------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| ![ZED-F9P](../../gnss/images/zed-f9p.png)                           | [ZED-F9P-01B](https://www.u-blox.com/en/product/zed-f9p-module) | u-blox ZED-F9P high-precision GNSS SMT module. GNSS bands: L2OF, L2C, E1B/C, B2I, E5b, L1C/A, L1OF, B1I. Concurrent GNSS: BeiDou, Galileo, GLONASS, GPS/QZSS. RTK 1 cm horizontal accuracy. |
| ![SparkFun GPS-16481](../../gnss/images/16481-sparkfun_zed-f9p.jpg) | [GPS-16481](https://www.sparkfun.com/products/16481)         | SparkFun GPS-RTK-SMA breakout board with ZED-F9P GNSS module. |
| ![ANN-MB-00](../../gnss/images/ann-mb-00.jpg)                       | SparkFun:<br/>[ANN-MB-00](https://www.sparkfun.com/products/15192)<br/><br/>u-blox:<br/>[ANN-MB-00](https://www.u-blox.com/en/product/ann-mb-series) | u-blox multi-frequency GNSS antenna (L1, L2/E5b/B2I), active magnet mount. Supports GPS, GLONASS, Galileo, and BeiDou. 5 m SMA cable. Designed for ZED-F9P. |
| ![Antenna](../../gnss/images/AA.200.151111.png)                            | [AA.200.151111](https://www.taoglas.com/product/active-multiband-gnss-mag-mount-antenna/) | Taoglas multi‑band GNSS antenna (GPS/QZSS-L1/L2, GLONASS-G1/G2/G3, Galileo-E1/E5a, and BeiDou-B1/B2) active magnet mount. Supports GPS, GLONASS, Galileo, and BeiDou. 1.5 m SMA cable. 63.2 x 67.2 mm. |
| ![Antenna](../../gnss/images/QHA.50.A.301111.png)                          | [QHA.50.A.301111](https://www.taoglas.com/product/qha-50-a-301111-colosseum-passive-quad-helix/) | Taoglas multi-band GNSS antenna (GPS/QZSS-L1/L2, GPS/QZSS/IRNSS-L5, QZSS-L6, Galileo-E1/E5a/E5b/E6, GLONASS-G1/G2/G3, BeiDou-B1/B2a/B2b/B3). Permanent mount. IP67-rated waterproof. 3 m RG-174 SMA cable. 94 mm (dia.). |
| ![Antenna](../../gnss/images/tw8000.jpg)                                   | [TW8889](https://www.tallysman.com/product/tw8889-dual-band-gnss-antenna/) | Tallysman multi‑band GNSS antenna (GPS/QZSS-L1/L2, GLONASS-G1/G2/G3, Galileo-E1/E5a, and BeiDou-B1/B2) active magnet mount. Supports GPS, GLONASS, Galileo, and BeiDou. 3 m SMA cable. 47 mm (dia.), 52 g. |
| ![Antenna](../../gnss/images/tal-33-7882-00-3000.jpg)                      | [TW7882](https://www.tallysman.com/product/tw7882-dual-band-gnss-antenna/) | Tallysman multi‑band GNSS antenna (GPS/QZSS-L1/L2, GLONASS-G1/G2/G3, Galileo-E1/E5a, and BeiDou-B1/B2) active magnet mount. Supports GPS, GLONASS, Galileo, and BeiDou. 3 m SMA cable. 69 mm (dia.), 180 g. |
| ![Antenna](../../gnss/images/hc-wide4cm.png)                               | [HC882](https://www.tallysman.com/product/hc882-dual-band-helical-antenna-l-band/) | Tallysman multi‑band helical GNSS antenna (GPS/QZSS-L1/L2, GLONASS-G1/G2/G3, Galileo-E1/E5a, and BeiDou-B1/B2) active magnet mount. Supports GPS, GLONASS, Galileo, and BeiDou. SMA. 44.2 mm (dia.), 42 g. |
| ![Antenna](../../gnss/images/ADFGP.50A.07.0100C_01.png)                    | [ADFGP.50A.07.0100C](https://www.taoglas.com/product/adfgp-50a-active-gnss-dual-stacked-patch/) | Taoglas embedded multi-band GNSS antenna (GPS/QZSS L1/L2, GLONASS G1/G2/G3, Galileo E1/E5a/E5b, BeiDou B1/B2a/B2b). 50 x 50 mm, 95.5 g. |
| ![Antenna](../../gnss/images/tw1829.jpg)                                   | [TW1889](https://www.tallysman.com/product/tw1889-embedded-dual-band-gnss-antenna/) | Tallysman embedded multi-band GNSS antenna (GPS/QZSS L1/L2, GLONASS G1/G2/G3, Galileo E1/E5b, BeiDou B1/B2). 48 mm (dia.), 37 g. |
| ![Antenna](../../gnss/images/tw3882E.png)                                  | [TW3887](https://www.tallysman.com/product/tw3887-embedded-dual-band-gnss-antenna/) | Tallysman multi-band GNSS antenna (GPS/QZSS-L1/L2, GLONASS-G1/G2/G3, Galileo-E1/E5a, and BeiDou-B1/B2). 60 mm (dia.), 70 g. |
