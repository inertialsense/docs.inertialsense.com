# NMEA GNSS Aiding IMX

GNSS receivers that output the NMEA ASCII protocol can be used to aid the IMX INS.

## Configure IMX for NMEA GNSS Input

1. Set `DID_FLASH_CONFIG.serXBaudRate` for the port used to match the receiver baud rate.

2. Configure GNSS1 using the EvalTool GNSS Settings tab or `DID_FLASH_CONFIG.ioConfig`.

   ![EvalTool GPS NMEA](../../gnss/images/evaltool_gps_nmea.png)

   | DID_FLASH_CONFIG            | Value      |
   | --------------------------- | ---------- |
   | ioConfig (firmware ≥ 1.8.5) | 0x00840040 |

3. Enable the following NMEA messages on the external GNSS receiver:

   | Message | Description                                                  |
   | ------- | ------------------------------------------------------------ |
   | **GNS** | GNSS fix data (preferred), or **GGA**: Global Positioning System fix data. |
   | **ZDA** | UTC time and date.                                           |
   | **RMC** | Recommended minimum specific GNSS data.                      |
   | **GSA** | GNSS DOP and active satellites.                              |

4. If the NMEA receiver supports RTK positioning, enable RTK rover mode by selecting **Precision Position External**. This runs the INS Kalman filter in high-accuracy mode and forwards RTK base station corrections to the external GNSS receiver.

   ![EvalTool RTK rover setting](../../gnss/images/evaltool_gps_f9p_rover.png)

   | DID_FLASH_CONFIG | Value      |
   | ---------------- | ---------- |
   | RTKCfgBits       | 0x00000002 |

## Electrical Interface

The external NMEA GNSS receiver can be connected to Serial 0, Serial 1, or Serial 2 (3.3 V TTL UART) on the IMX. See the [PCB Module](../../hardware/module_imx5.md) hardware page for the IMX pinout. Serial 0 and 2 are available on the main connector of the [Rugged-1](../../hardware/rugged1.md) and [Rugged-2](../../hardware/rugged2.md), and all serial ports are available on header H7 of the [EVB-2](../../hardware/EVB2.md).

## Enabling NMEA on ZED-F9P

The recommended protocol between the IMX and a ZED-F9P receiver is the u-blox binary protocol. The ZED-F9P can use NMEA if necessary. The following steps enable NMEA output on the u-blox ZED-F9P receiver.

1. Enable NMEA output using the [u-blox u-center](https://www.u-blox.com/en/product/u-center) application.
   - **Set the configuration** (u-center menu View > Configuration View). Change the following, and press **Send** to apply each change.
     - **PRT (Ports)** - Set the baud rate to match the IMX GPS port baud rate (e.g., `ser1BaudRate` 921600)
     - **PRT (Ports)** - Enable NMEA on the connected port/UART
     - **PRT (Ports)** - Enable RTCM3 on the connected port/UART if using RTK
     - **RATE (Rates)** - Measurement Period: 200 ms
     - **RATE (Rates)** - Navigation Rate: 1cyc
     - **MSG (Messages)** - Enable NMEA messages listed above for the connected port/UART (e.g., UART1 On)
       - F0-0D NMEA GxGNS
       - F0-08 NMEA GxZDA
       - F0-04 NMEA GxRMC
       - F0-02 NMEA GxGSA
   - **Save the configuration**: send CFG (Configuration) to 1 - FLASH, or press the **Save Config** button (gear icon), or select Receiver > Action > Save Config.
