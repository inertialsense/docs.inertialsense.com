# GPX GNSS Aiding IMX

The IMX can be configured for use with the Inertial Sense GPX-1 multi-band GNSS receiver, using either the EvalTool GPS Settings tab or the IMX `DID_FLASH_CONFIG.ioConfig` and `DID_FLASH_CONFIG.RTKCfgBits` fields.

| GPS Ports      | Value                                       |
| -------------- | ------------------------------------------- |
| GPS Source     | Serial 0, Serial 1, or Serial 2             |
| GPS Type       | GPX-1                                       |
| GPS1 Timepulse | *Disable* or IMX pin connected to GPX-1 PPS |

| RTK Rover    | Value                       |
| ------------ | --------------------------- |
| GPS RTK Mode | Precision Position or Compass |

| RTK Base                         | Value        |
| -------------------------------- | ------------ |
| Serial Port 0 (Single GNSS only) | GNSS1 - RTCM3 |
| USB Port                         | GNSS1 - RTCM3 |

The following sections describe how to interface and configure the IMX for operation with the GPX-1. See [RTK precision positioning](../../gnss/rtk_positioning_overview.md) and [RTK compassing](../../gnss/rtk_compassing.md) for RTK operating principles.

## Typical Interface

The IMX automatically configures the GPX-1 for communication.

## Rugged-4 (Coming Soon)

![Rugged INS](../../images/rugged2.png)

The Rugged-4 INS contains an onboard GPX-1 that supports RTK positioning and compassing. GPS 1 and GPS 2 are connected to serial port 0 on the IMX-5.

## Multi-Band GNSS Components

The following antennas are compatible with GPX-1 (L1/L5) installations.

| Item                                                    | Supplier#                                                    | Description                                                  |
| ------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| ![ANN-MB1-00](../../gnss/images/ANN-MB1.jpg)                       | SparkFun:<br/>[ANN-MB1-00](https://www.sparkfun.com/gnss-l1-l5-multi-band-high-precision-antenna-5m-sma.html)<br/><br/>u-blox:<br/>[ANN-MB1-00](https://www.u-blox.com/en/product/ann-mb1-antenna) | u-blox multi-frequency GNSS antenna (L1, L2/E5b/B2I) active magnet mount. Supports GPS, GLONASS, Galileo, and BeiDou. 5 m SMA cable. Designed for ZED-F9P.<br/>Dimensions: 82 × 60 × 22.5 mm |
| ![ADFGP.50A.07.0100C](../../gnss/images/ADFGP.50A.07.0100C_01-600x600.png) | Mouser:<br/>[ADFGP.50A.07.0100C](https://mou.sr/3QEZYgF)<br/><br/>Taoglas:<br/>[ADFGP.50A.07.0100C](https://www.taoglas.com/product/adfgp-50a-active-gnss-dual-stacked-patch/) | Embedded Active GNSS Dual Stacked Patch Antenna with 100 mm of 1.37 mm cable and IPEX MHFI<br/>Embedded Dual Patch, Dual Feed 4-Pin Assembly Covering Bands:<br/> • GPS/QZSS (L1/L2)<br/> • GPS/QZSS/IRNSS (L5)<br/> • Galileo (E1/E5a/E5b)<br/> • GLONASS (G1/G2/G3)<br/> • BeiDou (B1/B2a/B2b) <br/>Low Axial Ratio<br/>Cable: 100 mm of 1.37 mm<br/>Connector: IPEX MHFI (U.FL) <br/>Dimensions: 50 x 50 x 16.8 mm <br/>RoHS & Reach Compliant |
| ![AGVB.25A.07.0060A](../../gnss/images/AGVB.25A.07.0060A.png)                       | Mouser:<br>[AGVLB.25A/25B](https://www.mouser.com/ProductDetail/Taoglas/AGVB.25A.07.0060A?qs=QNEnbhJQKvaX8%2FxO3iw5qg%3D%3D) | GPS L1 / L5 & BeiDou B1 Active Stacked Patch Antenna Features: Single Feed Stacked Patch Assembly Covering Bands<br/> - GPS L1 & L5<br/> - BeiDou B1<br/> - IRNSS L5 <br/>Low axial ratio, tuned for center positioning on a 70 × 70 mm ground plane<br/>Dimensions: 25 x 25 x 12 mm <br/>Cable: 60 mm of Ø1.13 mm <br/>Connector: I-PEX MHF® I (U.FL Compatible) <br/>RoHS & REACH Compliant |
| ![APARC2511X-SGL2L5](../../gnss/images/APARC2511X-SGL2L5.png)      | Mouser:<br/>[APARC2511X-SGL2L5](https://www.mouser.com/ProductDetail/ABRACON/APARC2511X-SGL2L5?qs=OlC7AqGiEDnTfMlek7r93w%3D%3D) | Internal/embedded active patch antenna, IPEX (F) connector mount<br/>Dimensions: 25 x 25 x 11.6 mm |
