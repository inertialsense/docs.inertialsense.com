# Hardware Integration: EVB-2

<center>

![EVB-2](../images/evb-2.jpg)

</center>

The Inertial Sense EVB-2 is a development board containing the Inertial Sense IMX module. It builds on the EVB-1 and adds:

- 915 MHz XBee radio for RTK (real-time kinematic) corrections.
- Wi-Fi and Bluetooth Low Energy (BLE) for remote data viewing and logging.
- Onboard logging to a micro SD card.
- Dual antenna ports for GPS compassing.
- A companion Microchip SAME70 processor that bridges communication between the IMX and all other interfaces.

## Configurations

The EVB-2 supports several configurations, shown in the diagrams below. To change the configuration, press the **CONFIG** tactile switch on the EVB-2 until the CONFIG LED shows the desired mode.

| CBPreset |            Config LED            | Mode         | ON                              | OFF                                               |
| :------: | :------------------------------: | :----------- | ------------------------------- | --------------------------                        |
|    2     | ![](../images/circle-green.png)  | **Default**  | RS232                           | WiFi/BLE Module, XBee                             |
|    3     | ![](../images/circle-blue.png)   | **XBee**     | RS232, XBee                     | WiFi/BLE Module                                   |
|    4     | ![](../images/circle-purple.png) | **WiFi/BLE** | Wi-Fi/BLE Module,<br/>RS422/485 | XBee                                              |
|    5     | ![](../images/circle-cyan.png)   | **SPI<sup>\*</sup>** | SPI<sup>\*</sup>                | Wi-Fi/BLE Module, XBee                            |
|    6     | ![](../images/circle-yellow.png) | **USB/232**  | RS232, XBee                     | EVB2 to IMX Connection                           |
|    7     | ![](../images/circle-white.png)  | **USB/422/485**  | RS422/485                   | EVB2 to IMX Connection                           |
|    1     | ![](../images/circle-black.png)  | **Off**      |                                 | EVB2 to IMX Connection<br/>WiFi/BLE Module, XBee |

<sup>\*</sup>A reset is required after selecting this CBPreset to enable SPI on the IMX, so that IMX pin 10 (G9/nSPI_EN) is asserted during startup.

=== "![](../images/circle-green.png) Default"

    ![evb2blockdiagram](images/evb2-preset-2.svg)

=== "![](../images/circle-blue.png) XBee"

    ![evb2blockdiagram](images/evb2-preset-3.svg)

=== "![](../images/circle-purple.png) WiFi/BLE"

    ![evb2blockdiagram](images/evb2-preset-4.svg)

=== "![](../images/circle-cyan.png) SPI"

    ![evb2blockdiagram](images/evb2-preset-5.svg)

=== "![](../images/circle-yellow.png) USB/232"

    ![evb2blockdiagram](images/evb2-preset-6.svg)

=== "![](../images/circle-white.png) USB/422/485"

    ![evb2blockdiagram](images/evb2-preset-7.svg)

=== "![](../images/circle-black.png) Off"

    ![evb2blockdiagram](images/evb2-preset-1.svg)

In the USB hub modes (6-7), data is forwarded as follows:

- `DID_EVB_FLASH_CFG.uinsComPort` <-> all ports except XBee, WiFi, and XRadio.
- `DID_EVB_FLASH_CFG.uinsAuxPort` <-> XBee, WiFi, and XRadio. XBee and WiFi are enabled only when `DID_EVB_FLASH_CFG.cbPreset == EVB2_CB_PRESET_RS232_XBEE`.

`EVB2_PORT_UINS0` is the default value for both.

Bit `EVB2_PORT_OPTIONS_RADIO_RTK_FILTER` of `DID_EVB_FLASH_CFG.portOptions` allows only RTK corrections through `uinsAuxPort`, limiting wireless traffic to the essential RTK base data. This bit is enabled by default.

## EVB-2 Connections

### USB

The most commonly used interface on the EVB-2 is the `EVB USB` port. It provides power to the device and communication with the onboard SAME70 processor. When connected to a PC, the EVB-2 appears as a virtual COM port and can be configured to communicate with every other communication bus on the board. Use this USB port to update the EVB-2 firmware or bootloader.

The EVB-2 has a second USB port, `IMX USB`, which also supplies power but connects directly to the IMX on the EVB-2. Use this USB port to update the IMX firmware or bootloader.

### GPS Antenna(s)

When using GPS, connect an appropriate antenna to `GPS1 (J7)`. For GPS compassing, connect a second antenna to `GPS2 (J5)`. See the [GNSS Antennas](../gnss/gnss_antennas.md) page for more information on GPS antennas.

### XBee Antenna

When using the onboard XBee radio, make sure the XBee radio U.FL connector (U10) is connected to the EVB-2 U.FL connector (J8), and connect an appropriate antenna to the EVB-2 RP-SMA connector (J5).

To communicate with another XBee radio, the PID and NID must match on both radios. They are set with `DID_EVB_FLASH_CFG.radioPID` and `DID_EVB_FLASH_CFG.radioNID`. After setting them, reset the EVB-2 so the radio is configured. The XBee LED flashes yellow and then green when configuration succeeds, and red when it fails.

### Wi-Fi Antenna

The XBee radio can be used together with the Wi-Fi module. In that case, a Wi-Fi antenna must be connected to the U.FL port on the Wi-Fi module (U8).

To use Wi-Fi alone, connect the U.FL connector on the Wi-Fi module (U8) to the EVB-2 U.FL connector (J8), and connect the Wi-Fi antenna to the XBee RP-SMA connector (J5).

### Header Pinouts

- Header H1: JST-PH series connectors, 2 A maximum current per pin.
- All other headers: JST-GH series connectors, 1 A maximum current per pin.

#### H1 (Power)

| Pin                                                          | Name | Type | Description            |
| ------------------------------------------------------------ | ---- | ---- | ---------------------- |
| ![](../images/square-red.png) 1 | VIN  | -    | 4.5–17V supply voltage                    |
| ![](../images/square-black.png) 2 | GND  | -    | - |

#### H2 (CAN)

To enable the IMX CAN interface on H2, load the U5 transceiver IC (TCAN334) and remove the R27 jumper. To enable the EVB CAN interface on H2, load the U13 transceiver IC (TCAN334) and remove the R51 jumper.

| Pin                                | Name | Type | Description              |
| ---------------------------------- | ---- | ---- | ------------------------ |
| ![](../images/square-black.png) 1  | GND  | -    |                          |
| ![](../images/square-red.png) 2    | 3.3V | -    | 3.3V supply              |
| ![](../images/square-brown.png) 3  | CANL | I/O  | Low level CAN bus line.  |
| ![](../images/square-orange.png) 4 | CANH | I/O  | High level CAN bus line. |

#### H3 (RS-232/RS-485)

| Pin                                                          | Name          | Type | Description                                     |
| ------------------------------------------------------------ | ------------- | ---- | ----------------------------------------------- |
| ![](../images/square-black.png) 1 | GND           | -    | -                                               |
| ![](../images/square-brown.png) 2 | 232Tx-/485Tx- | O    | Serial output (RS232 transmit-, RS485 transmit-) |
| ![](../images/square-orange.png) 3 | 485Tx+        | O    | Serial output (RS485 transmit+)                 |
| ![](../images/square-yellow.png) 4 | 485Rx-        | I    | Serial input (RS485 receive-)                   |
| ![](../images/square-green.png) 5 | 232Rx/485Rx+  | I    | Serial input (RS232 receive, RS485 receive+)    |

#### H4 (External Radio)

| Pin                                | Name                                               | Type | Description                                                  |
| ---------------------------------- | -------------------------------------------------- | ---- | ------------------------------------------------------------ |
| ![](../images/square-black.png) 1  | GND                                                | -    | -                                                            |
| ![](../images/square-black.png) 2  | GND                                                | -    | -                                                            |
| ![](../images/square-black.png) 3  | GND                                                | -    | -                                                            |
| ![](../images/square-red.png) 4    | 3.3V                                               | -    | Separate radio 3.3V supply. Regulator can supply up to 3.5A. |
| ![](../images/square-red.png) 5    | 3.3V                                               | -    | " "                                                          |
| ![](../images/square-red.png) 6    | 3.3V                                               | -    | " "                                                          |
| ![](../images/square-brown.png) 7  | RxD                                                | I    | Serial input from radio transmit pin (TTL) PD25.             |
| ![](../images/square-orange.png) 8 | TxD                                                | O    | Serial output to radio receive pin (TTL) PD26.               |
| ![](../images/square-yellow.png) 9 | <span style="text-decoration: overline">RST</span> | O    | Reset pin                                                    |

#### H7 (IMX Connections)

Pins on H7 (IMX) are shared with the EVB-2 processor. When using H7, set the EVB-2 CBPreset to 6 or 7 (USB hub mode) so that the EVB-2 processor does not drive any I/O on H7.

| Pin                                 | Name                                          | Type | Default Type | Description                                                  |
| ----------------------------------- | --------------------------------------------- | ---- | ------------ | ------------------------------------------------------------ |
| ![](../images/square-black.png) 1   | GND                                           | -    |              | -                                                            |
| ![](../images/square-black.png) 2   | GND                                           | -    |              | -                                                            |
| ![](../images/square-red.png) 3     | 3.3V                                          | -    |              | 3.3V supply. Output if H1 is supplied. Otherwise can be 3.3V input. |
| ![](../images/square-red.png) 4     | DATA-RDY                                      | I/O  | I            | Indicates data is read to be read from IMX.                 |
| ![](../images/square-brown.png) 5   | G1/Rx2<sup>\*</sup>/RxCAN<sup>\*</sup>        | I/O  | I            | GPIO1. Serial 2 input (TTL). Serial input pin from CAN transceiver. |
| ![](../images/square-orange.png) 6  | G2/Tx2<sup>\*</sup>/TxCAN<sup>\*</sup>/STROBE | I/O  | O            | GPIO2. Serial 2 output (TTL). Serial output pin to CAN transceiver. Strobe time sync input. |
| ![](../images/square-yellow.png) 7  | G3/Tx0                                        | I/O  | O            | GPIO3. Serial 0 output (TTL)<br/>(tied to IMX-Ser0 Rx)      |
| ![](../images/square-green.png) 8   | G4/Rx0                                        | I/O  | I            | GPIO4. Serial 0 input (TTL)<br/>(tied to IMX-Ser0 Tx)       |
| ![](../images/square-blue.png) 9    | G5/SCLK/STROBE                                | I/O  | I            | GPIO5. SPI SCLK. Strobe time sync input.                     |
| ![](../images/square-purple.png) 10 | G6/Rx1/MOSI                                   | I/O  | I            | GPIO6. Serial 1 input (TTL). SPI MOSI<br/>(tied to IMX-Ser1 Tx) |
| ![](../images/square-white.png) 11  | G7/Tx1/MISO                                   | I/O  | O            | GPIO7. Serial 1 output (TTL). SPI MISO<br/>(tied to IMX-Ser1 Rx) |
| ![](../images/square-grey.png) 12   | G8/CS/STROBE                                  | I/O  | O            | GPIO8. SPI CS. Strobe time sync input.                       |
| ![](../images/square-brown.png) 13  | G9/nSPI_EN/STROBE<br/>/STROBE_OUT             | I/O  | I            | GPIO9. Hold LOW during boot to enable SPI on G5-G8. Strobe time sync input or output. |
| ![](../images/square-orange.png) 14 | GPS_PPS                                       | O    | O            | GPS PPS time synchronization output pulse (1Hz, 10% duty cycle) |

<sup>\*</sup>Available on IMX-3.2 and later.

#### H8 (SAME70 Connections)

| Pin                                 | Name        | Type | Default Type | Description                                                  |
| ----------------------------------- | ----------- | ---- | ------------ | ------------------------------------------------------------ |
| ![](../images/square-black.png) 1   | GND         | -    |              | -                                                            |
| ![](../images/square-black.png) 2   | GND         | -    |              | -                                                            |
| ![](../images/square-red.png) 3     | 3.3V        | -    |              | 3.3V supply. Output if H1 is supplied. Otherwise can be 3.3V input. |
| ![](../images/square-red.png) 4     | 3.3V        | -    |              | " "                                                          |
| ![](../images/square-brown.png) 5   | M1/TXD1     | O    | O            | GPIO1, USART 1 Output (TTL/SPI), Inverted Serial 1 Output (TTL) |
| ![](../images/square-orange.png) 6  | M2/RXD1     | I    | I            | GPIO2, USART 1 Input (TTL/SPI), Inverted Serial 1 Input (TTL) |
| ![](../images/square-yellow.png) 7  | M3/SCK1/QDA | I/O  |              | GPIO3, USART 1 Clock (SPI), Quadrature Encoder Input A       |
| ![](../images/square-green.png) 8   | M4/CS1/QDB  | I/O  |              | GPIO4, USART 1 Chip Select (SPI), Quadrature Encoder Input B |
| ![](../images/square-blue.png) 9    | M5/DA0/AD4  | I/O  |              | GPIO5, DAC 0, ADC 4                                          |
| ![](../images/square-purple.png) 10 | M6/DA1/AD5  | I/O  |              | GPIO6, DAC 1, ADC 5                                          |
| ![](../images/square-white.png) 11  | M7/AD10     | I/O  |              | GPIO7, ADC 10                                                |
| ![](../images/square-grey.png) 12   | M8/AD4      | I/O  |              | GPIO8, ADC 4                                                 |
| ![](../images/square-brown.png) 13  | M9/AD1      | I/O  |              | GPIO9, ADC 1                                                 |
| ![](../images/square-orange.png) 14 | M10/AD2     | I/O  |              | GPIO10, ADC 2                                                |

PWM and timer interrupt functions are not included in this table. See the MCU pin definition spreadsheet for details.

## IMX Connections

The EVB-2 ATSAME70 (E70) processor interfaces with the IMX over UART (serial 0 and 1) and SPI (serial 1).

### CAN Bus

To use the IMX CAN bus interface on the EVB-2, U5 (TCAN334 transceiver) must be loaded and R27 must not be loaded.

![IMX CAN on EVB-2](images/evb2_uins_can.png)

### SPI

To enable the SPI interface with the IMX, put the EVB-2 in CBPreset mode 5 (CONFIG LED cyan) and then reset the system. The EVB-2 (E70) project source code is available in the SDK for reference.

### Serial 2

To use serial 2, depopulate the IMX CAN transceiver (U5) and R27 to avoid contention on the data lines.

## Mechanical Dimensions

![EVB-2 Dimensions](images/Dimensions-and-Layer-Stack-Up.svg)

PCB with SMA connectors: 70.0 x 45.0 x 12.0 mm

Enclosure: 78.0 x 48.0 x 18.0 mm

## Using with Inertial Sense Software

Return to the [Getting Started](../../getting-started/Overview.md) page for programming, firmware updates, viewing data, and logging.

## Updating Firmware

Both the EVB-2 and IMX firmware can be updated through the EVB USB connector. Only the IMX firmware can be updated through the IMX USB connector.

## EVB-2 Design Files

![Open source hardware](../images/oshw.png)

The [EVB-2 PCB assembly design files](https://github.com/inertialsense/IS-hdw/tree/main/Products/EVB-2) are available as open source hardware on GitHub.

The full board schematics are [on GitHub](https://github.com/inertialsense/IS-hdw/blob/main/Products/EVB-2/EVB-2-1/Schematic/EVB-2-1-2_Schematic%20Prints.PDF).

## Related Parts

| Part   | Manufacturer | Manufacturer # | Description                                                  |
| ------ | ------------ | -------------- | ------------------------------------------------------------ |
| H7, H8 | JST          | GHR-14V-S      | 14 pin connector 1.25mm pitch for IMX and SAME70 connection. |
| H1     | JST          | PHR-2          | 2 pin connectors 2.00mm pitch for input power.               |

## XBee Radio Frequencies

The EVB-2 ships with a 915 MHz XBee radio. For 868 MHz operation, use the European version of the XBee Pro SX module.    

| XBee Pro SX Part#        | Frequency | Frequency Band  |
| ------------------------ | --------- | --------------- |
| XBP9X-DMUS-001 (default) | 915 MHz   | 902MHz ~ 928MHz |
| XB8X-DMUS-001 (Europe)   | 868 MHz   | 863MHz ~ 870MHz |
