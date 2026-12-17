# Hardware Integration: GPX-1 Module

<center>

![GPX-1](../images/GPX-1_500w_both.png)

</center>

## Pinout

The GPX-1 module footprint and pinout are similar to those of the IMX-5, with the common power and interface pins in the same locations. The GPX-1 footprint is extended for additional GNSS inputs and outputs. The GPX-1 is designed to work together with the IMX.

<center>

![Module pinout](images/gpx1_pinout.svg)

</center>

<center>GPX-1 pinout, top view</center>

| Pin  | Name                                          | Type | Description                                                  |
| ---- | --------------------------------------------- | ---- | ------------------------------------------------------------ |
| 33-37 | Not connected | - | Not connected internally. Connect to ground (GND). |
| 0    | GND                              |  Power  | Supply ground on center pads. |
| 11,13,15,31 | GND                              | Power | Supply ground |
| 1    | USB_P                                         | I/O  | USB full-speed data positive line. USB will be supported in a future firmware update. |
| 2    | USB_N                                         | I/O  | USB full-speed data negative line. USB will be supported in a future firmware update. |
| 3    | VBKUP                                       | Power | Backup supply voltage input (1.75 V to 3.6 V). A future firmware update will use this supply to retain GNSS ephemeris, almanac, and other operating parameters for faster startup when VCC is restored. This pin **must** be connected to a backup battery or to VCC. |
| 4    | G1/Rx2/RxCAN/SCL                              | I/O  | GPIO1 <br />Serial 2 input (TTL) <br />Serial input pin from CAN transceiver<sup>\*</sup> <br />I2C SCL line |
| 5    | G2/Tx2/TxCAN/SDA/STRB                        | I/O  | GPIO2 <br />Serial 2 output (TTL)<br /> Serial output pin to CAN transceiver<sup>\*</sup><br /> I2C SDA line<br />Strobe time sync input |
| 6    | G6/Rx1/MOSI                                   | I/O  | GPIO6<br /> Serial 1 input (TTL)<br /> SPI MOSI                        |
| 7    | G7/Tx1/MISO                                   | I/O  | GPIO7<br /> Serial 1 output (TTL)<br /> SPI MISO                       |
| 8    | G8/CS/STRB                                  | I/O  | GPIO8<br /> SPI CS<br /> Strobe time sync input                       |
| 9    | G5/SCLK/STRB                                | I/O  | GPIO5<br /> SPI SCLK<br /> Strobe time sync input                     |
| 10   | G9/nSPI_EN/STRB/DRDY        | I/O  | GPIO9<br />SPI Enable: Hold LOW during boot to enable SPI on G5-G8<br />Strobe time sync input or output<br />SPI data ready (alternate location) |
| 12  | GNSS1_RF                            | I    | GNSS1 antenna RF input. Use an active antenna or LNA with a gain of 15-25dB. Place the LNA as close to the antenna as possible. Filtered 3.3 V from VAUX is injected onto the pad to power active antennas (power injection can be disabled in software). Connect to ground through a 5 V to 14 V TVS diode for ESD and surge protection (e.g., Littelfuse PESD0402-140). |
| 14 | GNSS2_RF                           | I    | GNSS2 antenna RF input. Same requirements as GNSS1_RF. |
| 16 | VCC_RF | O | Supply output for GNSS active antennas. Connect VCC_RF through a 33-120 nH inductor (e.g., Murata LQW15ANR12J00D, 110 mA max) to GNSS1_RF and GNSS2_RF to supply DC power to the active antennas. VCC_RF is supplied from VAUX through an onboard 1 A load switch and 10 Ω resistor. Disable it by setting `GPX_SYS_CFG_BITS_DISABLE_VCC_RF` (0x00000001) in `DID_GPX_FLASH_CFG.sysCfgBits`. |
| 17-19 | Not connected | - | Not connected internally. Connect to ground (GND). |
| 20 | G20/LNA-EN | I/O | GPIO20 |
| 21 | GNSS2_PPS | O | GNSS2 PPS time synchronization output pulse (1Hz, 10% duty cycle). Can be disabled with `GPX_SYS_CFG_BITS_DISABLE_PPS_OUTPUT` (see [GPX Configuration](../gpx/configuration.md)). |
| 22   | nRESET                                        | I    | System reset on logic low. May be left unconnected if not used. |
| 23   | G14/SWCLK                                     | I/O  | GPIO14                                       |
| 24   | G13/DRDY/XSDA                                 | I/O  | GPIO13<br /> SPI Data Ready<br /> Alt I2C SDA                                           |
| 25   | G12/XSCL                                      | I/O  | GPIO12<br /> Alt I2C SCL                                                  |
| 26   | G11/SWDIO                                     | I/O  | GPIO11                                                             |
| 27   | G10/BOOT                                      | I/O  | Leave unconnected. BOOT mode used in manufacturing. **Warning:** asserting a logic high (+3.3V) causes the GPX to reboot into ROM bootloader (DFU) mode. |
| 28   | G4/Rx0                                        | I/O  | GPIO4<br /> Serial 0 input (TTL)                                  |
| 29   | G3/Tx0                                        | I/O  | GPIO3<br /> Serial 0 output (TTL)                                 |
| 30   | GNSS1_PPS                                     | O    | GNSS1 PPS time synchronization output pulse (1Hz, 10% duty cycle). Can be disabled with `GPX_SYS_CFG_BITS_DISABLE_PPS_OUTPUT` (see [GPX Configuration](../gpx/configuration.md)). |
| 32   | VCC                                           | Power | 1.8V to 3.3V supply input.                                       |
| 38 | G16/QDEC0.A | I/O | GPIO16 |
| 39 | G17/QDEC0.B | I/O | GPIO17 |
| 40 | VAUX | Power | Supply input for USB and VCC_RF (GNSS antenna supply). Connect to +3.3 V (3.0 V to 3.6 V) to supply USB and VCC_RF. Can be left floating if USB and VCC_RF are not used; must not be connected to ground. |
| 41 | G18/QDEC1.A | I/O | GPIO18 |
| 42 | G19/QDEC1.B | I/O | GPIO19 |

<sup>\*</sup>External transceiver required for CAN interface.

## Application

### GNSS-INS Block Diagram

![GPX-1 Block Diagram](images/gpx1_imx1_host_diagram.svg)

### Typical Application: GPX-1 IMX-5

The following schematic shows the recommended interconnection of the GPX-1 and IMX-5. To enable the GNSS PPS1 and PPS2 time synchronization inputs on the IMX-5, set the corresponding enable bits in `DID_FLASH_CONFIG.ioConfig` and `DID_FLASH_CONFIG.ioConfig2`.

![GPX-1 Typical Application](images/gpx1_imx5_typical_app.svg)

| Designator | Manufacturer | Part Number    | Description                      |
| ---------- | ------------ | -------------- | -------------------------------- |
| D1, D2     | Littelfuse   | PESD0402-140   | TVS DIODE 14VWM 40VC 0402        |
| I1, I4     | Murata       | LQW15ANR12J00D | FIXED IND 120NH 110MA 2.66OHM SM |

![GPX-1 IMX-5 Layout](images/gpx1_imx5_layout_3d.png)

## Layout Guidance

### GNSS_RF Trace

The GNSS_RF traces must be designed for the combined GNSS L1 + L5 signal band, with 50 Ω line impedance. The trace width for 50 Ω is calculated from the PCB stackup and material (for example, FR-4 with a dielectric permittivity of 4.2).

A grounded coplanar RF trace is recommended because, with adequate vias to the ground layer, it provides the most shielding from noise. The RF trace must be shielded by vias to ground along its entire length, and the GNSS1_RF and GNSS2_RF pads should be surrounded by vias.

## Design Guidance

### Backup Battery

To minimize time to first fix (TTFF) after power-down (warm and hot starts), connect a backup battery to VBKUP.

- Verify that the backup supply can provide the backup current specified in the GPX-1 datasheet.
- Allow all I/O, including UART and other interfaces, to float (high impedance) in battery backup mode (backup battery connected with VCC removed).

### RF Front-end Circuit Options

!!! important
    Active antenna(s) are required for the GPX-1.

## Manufacturing

### Soldering

The GPX-1 can be reflow soldered. See the [Reflow Information](reflow.md) page for details.

### Tape Packaging

GPX-1 modules are available in **cut tape** and **tape and reel** packaging. The following image shows the feed direction and the orientation of the GPX-1 module on the tape:

![GPX-1 Tape](images/GPX_Tape.png)

The feed direction to the pick-and-place machine is indicated by the location of GPX-1 pin 1. With pin 1 at the bottom of the tape, the tape feeds from the reel (to the right of the figure) toward the left.

The GPX-1 tape dimensions are shown in the drawing below:

<object data="https://docs.inertialsense.com/mechanical/Tape_and_Reel_GPX.pdf" type="application/pdf" width="700px" height="600px" >
    <embed src="https://docs.inertialsense.com/mechanical/Tape_and_Reel_GPX.pdf" type="application/pdf" />
</object>

<!-- ### Reels
The GPS-1 modules are delivered in quantities of 100 pieces on a reel. -->

## Hardware Design

### Recommended PCB Footprint and Layout

Place a single 100 nF ceramic decoupling capacitor close to module pins 31 and 32 (GND and Vcc). The capacitor should be on the same side of the PCB as the GPX, with no vias between the capacitor and the Vcc and GND pins.

[Download PDF](https://docs.inertialsense.com/mechanical/IS-GPX-1.0_Dimensions_and_Pinout_GPX-1.pdf)

<object data="https://docs.inertialsense.com/mechanical/IS-GPX-1.0_Dimensions_and_Pinout_GPX-1.pdf" type="application/pdf" width="700px" height="1150px" >
    <embed src="https://docs.inertialsense.com/mechanical/IS-GPX-1.0_Dimensions_and_Pinout_GPX-1.pdf" type="application/pdf" />
</object>


## Design Files

<img src="https://www.oshwa.org/wp-content/uploads/2014/03/oshw-logo.svg" width="100" align="right" />

Open source hardware design files, libraries, and example projects for the GPX module are in the [Inertial Sense Hardware Design repository](https://github.com/inertialsense/IS-hdw) on GitHub. They include schematic and layout files for printed circuit board designs, and 3D STEP models of Inertial Sense products for CAD and circuit board design.

### Reference Design Projects

Reference design projects for the GPX-1 are not yet available.
