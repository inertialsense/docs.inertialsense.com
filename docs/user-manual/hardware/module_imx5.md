# Hardware Integration: IMX-5 Module

!!! warning
    The IMX-5 product series is approaching end of life. See the [end-of-life notice](http://docs.inertialsense.com/datasheets/IMX-5_EOL_Notice_v3_1.pdf).

<center>

![IMX-5](../images/IMX_5.0_800w.jpg)

</center>

## Pinout

<center>

![Module pinout](images/imx5_pinout.svg)

</center>

<center>IMX-5 pinout, top view</center>

| Pin  | Name                                          | I/O  | Description                                                  |
| ---- | --------------------------------------------- | ---- | ------------------------------------------------------------ |
| 23-29, 31,32 | Not connected                               |  -   | Not connected internally. Connect to ground (GND). |
| 30 | Not connected | - | Not connected internally.  (For IMX-6 compatibility, this pin must be tied to 3.3V to enable IMX-6 USB operation.) |
| 0,11,21 | GND                                           | -    | Supply ground |
| 1    | USB_P                                         | I/O  | USB data positive line                                       |
| 2    | USB_N                                         | I/O  | USB data negative line                                       |
| 3    | VBKUP                                  | I   | Connect VBKUP to VCC. |
| 4    | G1/Rx2/RxCAN/SCL  | I/O  | GPIO1 <br />Serial 2 input (TTL) <br />Serial input pin from CAN transceiver<sup>\*</sup> <br />I2C SCL line |
| 5    | G2/Tx2/TxCAN/SDA/STRB | I/O  | GPIO2 <br />Serial 2 output (TTL)<br /> Serial output pin to CAN transceiver<sup>\*</sup><br /> I2C SDA line<br />Strobe time sync input |
| 6    | G6/Rx1/MOSI                                   | I/O  | GPIO6<br /> Serial 1 input (TTL)<br /> SPI MOSI                        |
| 7    | G7/Tx1/MISO                                   | I/O  | GPIO7<br /> Serial 1 output (TTL)<br /> SPI MISO                       |
| 8    | G8/CS/STRB                                  | I/O  | GPIO8<br /> SPI CS<br /> Strobe time sync input                       |
| 9    | G5/SCLK/STRB                                | I/O  | GPIO5<br /> SPI SCLK<br /> Strobe time sync input                     |
| 10   | G9/nSPI_EN/STRB/DRDY             | I/O  | GPIO9<br />SPI Enable: Hold LOW during boot to enable SPI on G5-G8<br />Strobe time sync input or output. <br />SPI DRDY alternate pin (active-high: data available when high) |
| 12   | nRESET                                        |  I   | System reset on logic low. May be left unconnected if not used. |
| 13   | G14/SWCLK                                | I/O    | GPIO14                                       |
| 14   | G13/XSDA/PPS2/DRDY                    |   I/O   | GPIO13<br />GNSS2 PPS<br />SPI data available when high<br /> Alt I2C SDA                        |
| 15   | G12/XSCL/SWO                              | I/O    | GPIO12<br /> Alt I2C SCL                                                  |
| 16   | G11/SWDIO                                      | I/O    | GPIO11                                                             |
| 17   | G10/BOOT                         | I/O    | Leave unconnected. BOOT mode used in manufacturing. **Warning:** asserting a logic high (+3.3V) causes the IMX to reboot into ROM bootloader (DFU) mode. |
| 18   | G4/Rx0                                        | I/O  | GPIO4<br /> Serial 0 input (TTL)                                  |
| 19   | G3/Tx0                                        | I/O  | GPIO3<br /> Serial 0 output (TTL)                                 |
| 20   | G15/PPS1                              | I   | GNSS PPS time synchronization pulse input. |
| 22   | VCC                                           | I   | 3.3V supply input                                |

<sup>\*</sup>External transceiver required for CAN interface.

## Application

### UART Interface

The following schematic shows a typical setup for the IMX-5 module. If the system processor cannot update the IMX firmware, add a header on another IMX serial port so the firmware can be updated from an external computer. The reset line is not needed for typical use.

![IMX-5 UART interface](../images/interface_uart.svg)

### SPI Interface

The SPI interface is enabled by holding pin 10 low during startup.

![IMX-5 SPI interface](../images/interface_spi.svg)

## Manufacturing
### Soldering

The IMX-5 can be reflow soldered. See the [Reflow Information](reflow.md) page for details.

### Tape Packaging

IMX-5 modules are available in **cut tape** and **tape and reel** packaging. The following image shows the feed direction and the orientation of the IMX-5 module on the tape:

![IMX-5 Tape](images/IMX_Tape.png)

The feed direction to the pick-and-place machine is indicated by the location of IMX-5 pin 1. With pin 1 at the bottom of the tape, the tape feeds from the reel (to the right of the figure) toward the left.

The IMX-5 tape dimensions are shown in the drawing below:

<object data="https://docs.inertialsense.com/mechanical/Tape_and_Reel_IMX.pdf" type="application/pdf" width="700px" height="600px" >
    <embed src="https://docs.inertialsense.com/mechanical/Tape_and_Reel_IMX.pdf" type="application/pdf" />
</object>

<!-- ### Reels
The GPS-1 modules are delivered in quantities of 100 pieces on a reel. -->

## Hardware Design

### Recommended PCB Footprint and Layout

Place a single 100 nF ceramic decoupling capacitor close to IMX pins 21 and 22 (GND and Vcc). The capacitor should be on the same side of the PCB as the IMX, with no vias between the capacitor and the Vcc and GND pins. The default forward direction (X axis) is indicated in the PCB footprint figure and on the IMX shield. The forward direction can be reconfigured in software.

[Download PDF](https://docs.inertialsense.com/mechanical/IS-IMX-5.0_Dimensions_and_Pinout_IMX-5.pdf)

<object data="https://docs.inertialsense.com/mechanical/IS-IMX-5.0_Dimensions_and_Pinout_IMX-5.pdf" type="application/pdf" width="700px" height="1150px" >
    <embed src="https://docs.inertialsense.com/mechanical/IS-IMX-5.0_Dimensions_and_Pinout_IMX-5.pdf" type="application/pdf" />
</object>

## Design Files

<img src="https://www.oshwa.org/wp-content/uploads/2014/03/oshw-logo.svg" width="100" align="right" />

Open source hardware design files, libraries, and example projects for the IMX module are in the [Inertial Sense Hardware Design repository](https://github.com/inertialsense/IS-hdw) on GitHub. They include schematic and layout files for printed circuit board designs, and 3D STEP models of Inertial Sense products for CAD and circuit board design.

### Reference Design Projects

The EVB-2 and IG-1 circuit board projects are reference designs that show how to implement the IMX PCB module.

- [EVB-2 evaluation board](https://github.com/inertialsense/IS-hdw/tree/main/Products/EVB-2)

- [IG-1 module](https://github.com/inertialsense/IS-hdw/tree/main/Products/IG-1)
