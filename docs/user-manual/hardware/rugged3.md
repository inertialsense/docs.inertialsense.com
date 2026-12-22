# Hardware Integration: RUG-3-IMX-5 (Rugged-3)
!!! warning
    The IMX-5 product series is approaching end of life. See the [end-of-life notice](http://docs.inertialsense.com/datasheets/IMX-5_EOL_Notice_v3_1.pdf).

<center>

![Rugged unit](../images/RUG-3.0-G2.png)

</center>

The **RUG-3-IMX-5** series adds a rugged aluminum enclosure and RS232, RS485, and CAN bus interfaces to the IMX-5.

The **RUG-3-IMX-5-RTK** includes a multi-frequency GNSS receiver with RTK precision position for INS sensor fusion of roll, pitch, heading, velocity, and position.

The **RUG-3-IMX-5-Dual** includes two multi-frequency GNSS receivers with RTK precision position and dual GNSS heading (compassing).

- Integrated CAN transceiver, RS232, RS485, TTL serial, USB, and SPI interfaces.
- Dual onboard multi-band GNSS receiver(s).
- Dual antenna ports for GPS compassing.

## Features

- **Tactical Grade IMU**
  - **Gyro: 1.7 °/hr Bias Instability, 0.16 °/√hr ARW**
  - **Accel: 19 µg Bias Instability, 0.02 m/s/√hr VRW**
- **INS, AHRS**
  - **Dynamic: 0.04° Roll/Pitch, 0.13° Heading**
  - **Static: 0.1° Roll/Pitch, 0.5° Heading**
- Up to 8 kHz IMU Output Data Rate
- Dual onboard multi-band (L1/L2/E5) GNSS receivers
- Dual MMCX antenna ports for GPS compassing
- Size: 25.4 x 25.4 x 20.0 mm
- Lightweight: 14 g
- Low power consumption: <1500 mW
- UART x3, RS232, RS485, CAN, and SPI interfaces
- Integrated CAN and RS232 / RS485 transceivers
- Voltage regulation for 4 V to 20 V input

## Applications

- Drone Navigation
- Unmanned Vehicle Payloads
- Ground and Aerial Survey
- Automotive Navigation
- Stabilized Platforms
- Antenna and Camera Pointing
- First Responder and Trackers
- Health, Fitness, and Sport Monitors
- Robotics and Ground Vehicles
- Maritime

## Connecting Your Unit

For basic evaluation, the easiest way to connect to the Rugged is with the USB to Gecko connector cable included in the evaluation kit. The cable provides power and communication with the installed module through a USB virtual COM port.

### GPS Antenna Ports

When using GPS, connect an appropriate antenna to MMCX port **1** (**GPS1**). For RTK compassing, connect a second antenna to MMCX port **2** (**GPS2**).

## Pinout

!!! warning
    The pin numbering of the Rugged main connector does not match the connector manufacturer's numbering. See the pinout image below for the correct pin numbering.

The following table shows the Rugged-3 pinout. Pin functions depend on `DID_FLASH_CONFIG.platformConfig` (see [I/O Configuration](#io-configuration) below).

<center>

![RUG-3 main connector pinout](images/rug4_pinout.svg)

</center>

<center>Main connector pinout, viewed facing the connector on the unit (not the cable)</center>

| Rugged<br/>Pin | IMX<br/>Pin      | Name                                                | I/O           | Description                                                  |
| -------------- | ---------------- | :-------------------------------------------------- | ------------- | ------------------------------------------------------------ |
| 1              |                  | GND                                                 | PWR           | -                                                            |
| 2              | G9               | nSPI_EN/STRB/DRDY                                   | I/O           | (Includes 3K ohm series resistor)<br />SPI Enable: Hold LOW during boot to enable SPI on G5-G8<br />G9-Strobe time sync input or output. <br />SPI data ready |
| 3              |                  | VIN                                                 | PWR           | 4V-20V supply voltage input                                  |
| 4              |                  | USB.D+                                              | I/O           | USB data positive line                                       |
| 5              |                  | PPS1                                                | O             | GNSS 1 PPS time synchronization output pulse (1Hz, 10% duty cycle) |
| 6              |                  | USB.D-                                              | I/O           | USB data negative line                                       |
| 7              | G3<br/>G2<br/>G5 | Tx0<br/>485Tx1+<br/>SCLK                            | O<br/>O<br/>I | Serial 0 output (TTL or RS232)<br/>Serial 1 output+ (RS485/RS422)<br/>SPI clock |
| 8              | G2<br/>G2<br/>G7 | Tx2<br/>485Tx1-<br/>Tx1, MISO                       | O<br/>O<br/>O | Serial 2 output (TTL)<br/>Serial 1 output- (RS485/RS422)<br/>Serial 1 output (TTL or RS232), SPI MISO |
| 9              | G4<br/>G1<br/>G8 | Rx0<br/>485Rx1-<br/>CS, G8_STROBE                   | I<br/>I<br/>I | Serial 0 input (TTL or RS232)<br/>Serial 1 input- (RS485/RS422)<br/>SPI chip select, G8-Strobe time sync input |
| 10             | G1<br/>G1<br/>G6 | Rx2<br/>485Rx1+<br/>Rx1, MOSI                       | I<br/>I<br/>I | Serial 2 input (TTL)<br/>Serial 1 input+ (RS485/RS422)<br/>Serial 1 input (TTL or RS232), SPI MOSI |
| 11             | G1<br/>G1        | CANL<sup>\*</sup><br/>Rx2<sup>\*\*</sup>            | I/O<br/>I     | High level (CAN bus)<br/>Serial 2 input (TTL)<sup>\*\*</sup> |
| 12             | G2<br/>G2        | CANH<sup>\*</sup><br/>Tx2, G2_STROBE<sup>\*\*</sup> | I/O<br/>I/O   | Low level (CAN bus)<sup>\*</sup>. <br/>Serial 2 output (TTL)<sup>\*\*</sup>, G2-Strobe time sync input<sup>\*\*</sup> |

<sup>\* The CAN bus is enabled by default on pins 11,12 (R16,R17 removed and R14,R15 loaded with 0402 zero ohm jumpers).<br/>\** To disable CAN bus and enable Serial2 TTL or STROBE on pins 11,12, remove R14,R15 and load R16,R17 with 0402 zero ohm jumpers.</sup>

![Rugged-3 Pin 11,12 SMT Jumpers](images/rug3_can_ser2_jumpers.png)

## I/O Configuration

The Rugged 3 MAIN connector pinout can be configured for USB, TTL, RS232, RS485, and CAN by setting `DID_FLASH_CONFIG.platformConfig`.

| RUG-3 Pin<br/>IMX Pin | 7,9<br/>G3,G4<br/>(G5,G8) | 8,10<br/>G1,G2          | 11,12<br/>G1,G2 | GPS1 | GPS2 |
| --------------------- | ------------------------- | ----------------------- | --------------- | ---- | ---- |
| **I/O Preset**        |                           |                         |                 |      |      |
| 1 *                   | S0-RS232                  |                         | CAN             | S1   |      |
| 2                     | S0-TTL                    |                         | CAN             | S1   |      |
| 3                     | S0-TTL                    | S2-TTL or<br/>G2-STROBE |                 | S1   |      |
| 4                     | S0-RS232                  | S1-RS232                |                 | S2   |      |
| 5                     | S1-RS485                  | S1-RS485                |                 | S2   | S0   |
| 6                     | SPI or<br/>G8-STROBE      | SPI                     |                 | S2   | S0   |
| 7 **                  |                           | S1-RS232                |                 | S2   | S0   |
| 8                     |                           |                         | CAN             | S1   | S0   |
| 9                     |                           | S2-TTL                  |                 | S1   | S0   |

<sup>\* RUG-3-G0 default<br/>\** RUG-3-G2 default</sup>

## Hardware Versions

The following lists the differences between RUG-3 hardware versions.

**RUG-3.1**

Use platform config RUG-3 with this hardware version.

- GPS1 PPS line connected to IMX G15 (pin 20).

- RS485 Tx pin polarity swapped between pins 7 and 8 (relative to RUG-2).

**RUG-2.1** (RUG-3.0)

Use platform config RUG-2.1 with this hardware version.

- GPS1 PPS line connected to IMX G9 (pin 10).
- MAIN pin 5 is connected to IMX G15 (pin 20).
- MAIN pin 5 is not connected to GPS1 PPS.

## Related Parts

| Part                    | Manufacturer        | Manufacturer #       | Description                                   |
| ----------------------- | ------------------- | -------------------- | --------------------------------------------- |
| Main Connector          | Harwin              | G125-FC11205L0-0150L | 1.25MM F/F 12POS 26AWG 150MM                  |
| GPS antenna SMA adapter | Crystek Corporation | CCSMX-FBM-RG178-6    | 6" MMCX to SMA GPS antenna adapter cable.     |
| GPS antenna SMA adapter | Crystek Corporation | CCSMX1-FBM-RG178-6   | 6" R/A MMCX to SMA GPS antenna adapter cable. |

See the [Multi-Band GNSS page](../imx/gnss-aiding/imx_gnss_ublox.md#multi-band-gnss-components) for GNSS antenna options for an L1/L2 receiver (Rugged-3).

See the [Multi-Band GNSS page](../imx/gnss-aiding/imx_gnss_gpx.md#multi-band-gnss-components) for GNSS antenna options for an L1/L5 receiver (GPX-1).

## Design Files

3D STEP (`.step`) CAD models of the Rugged-3 for mechanical design are in the [Inertial Sense Hardware Design repository](https://github.com/inertialsense/IS-hdw) on GitHub. Each model is a `.step` file inside a zip archive.

The product [datasheets](../../datasheets/datasheets.md) and [mechanical drawings](../../mechanical/mechanical_drawings.md) (dimensions and pinouts) are also available on this site.

| Product | STEP model |
|---|---|
| RUG-3-IMX-5-RTK | [RUG-3.0-G0.zip](https://github.com/inertialsense/IS-hdw/blob/main/Products/RUG-3/RUG-3-0-G0/3D_Model/RUG-3.0-G0.zip) |
| RUG-3-IMX-5-Dual | [RUG-3.0-G2.zip](https://github.com/inertialsense/IS-hdw/blob/main/Products/RUG-3/RUG-3-0-G2/3D_Model/RUG-3.0-G2.zip) |

## Using with Inertial Sense Software

Return to the [Getting Started](../../getting-started/Overview.md) page for programming, firmware updates, viewing data, and logging. 
