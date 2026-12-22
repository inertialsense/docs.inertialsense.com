# Hardware Integration: IMX-6 Module

<center>

![IMX-6](../images/IMX_6.0_800w.jpg)

</center>

## Pinout

<center>

![IMX-6 module pinout](images/imx6_pinout.svg)

</center>

<center>IMX-6 pinout, top view</center>

| Pin  | Name                                          | I/O  | Description                                                  |
| ---- | --------------------------------------------- | ---- | ------------------------------------------------------------ |
| 23-27 | Not connected                               |  -   | Not connected internally. Connect to ground (GND). |
| 0,11,21 | GND                                           | -    | Supply ground |
| 1    | USB_P                                         | I/O  | USB data positive line                                       |
| 2    | USB_N                                         | I/O  | USB data negative line                                       |
| 3    | VBKUP                                  | I   | Battery backup input, reserved for future firmware support of deep sleep and warm/hot start (not currently supported). VBKUP may be connected to a 1.4 V to 3.6 V backup battery. If no backup battery is used, VBKUP **must** be tied to VCC. |
| 4       | G1/Rx2/RxCAN/SCL  | I/O  | GPIO1 <br />Serial 2 input (TTL) <br />Serial input pin from CAN transceiver<sup>\*</sup> <br />I2C SCL line |
| 5    | G2/Tx2/TxCAN/SDA/STRB | I/O  | GPIO2 <br />Serial 2 output (TTL)<br /> Serial output pin to CAN transceiver<sup>\*</sup><br /> I2C SDA line<br />Strobe time sync input |
| 6    | G6/Rx1/MOSI                                   | I/O  | GPIO6<br /> Serial 1 input (TTL)<br /> SPI MOSI                        |
| 7    | G7/Tx1/MISO                                   | I/O  | GPIO7<br /> Serial 1 output (TTL)<br /> SPI MISO                       |
| 8    | G8/CS/STRB                                  | I/O  | GPIO8<br /> SPI CS<br /> Strobe time sync input                       |
| 9    | G5/SCLK/STRB                                | I/O  | GPIO5<br /> SPI SCLK<br /> Strobe time sync input                     |
| 10   | G9/nSPI_EN/STRB/DRDY             | I/O  | GPIO9<br />SPI Enable: Hold LOW during boot to enable SPI on G5-G8<br />Strobe time sync input or output. <br />SPI data ready (DRDY) is active-high on this alternate pin; data is available when high  |
| 12   | nRESET                                        |  I   | System reset on logic low. May be left unconnected if not used. |
| 13   | G14/SWCLK                                | I/O    | GPIO14                                       |
| 14   | G13/XSDA/PPS2/DRDY                    |   I/O   | GPIO13<br />GNSS2 PPS<br />Data Ready (DRDY) is active high<br /> Alt I2C SDA                        |
| 15   | G12/XSCL/SWO                              | I/O    | GPIO12<br /> Alt I2C SCL                                                  |
| 16   | G11/SWDIO                                      | I/O    | GPIO11                                                             |
| 17   | G10/BOOT                         | I/O    | Leave unconnected. BOOT mode used in manufacturing. **Warning:** asserting a logic high (+3.3V) causes the IMX to reboot into bootloader (DFU) mode. |
| 18   | G4/Rx0                                        | I/O  | GPIO4<br /> Serial 0 input (TTL)                                  |
| 19   | G3/Tx0                                        | I/O  | GPIO3<br /> Serial 0 output (TTL)                                 |
| 20   | G15/PPS1                              | I   | GNSS PPS time synchronization pulse input. |
| 22   | VCC                                           | I   | 3.3V supply input                                |
| 28 | QDEC0.A | I | Ground vehicle wheel sensor 0 quadrature channel A input. Has an internal pull-up/pull-down resistor and can be left floating if not used. |
| 29 | QDEC0.B | I | Ground vehicle wheel sensor 0 quadrature channel B input. Has an internal pull-up/pull-down resistor and can be left floating if not used. |
| 30 | VUSB | I | 3.0V to 3.6V required for USB operation.  Can be left floating if USB is not used; must not be connected to ground. |
| 31 | QDEC1.A | I | Ground vehicle wheel sensor 1 quadrature channel A input. Has an internal pull-up/pull-down resistor and can be left floating if not used. |
| 32 | QDEC1.B | I | Ground vehicle wheel sensor 1 quadrature channel B input. Has an internal pull-up/pull-down resistor and can be left floating if not used. |

<sup>\*</sup>External transceiver required for CAN interface.

## Application

### UART Interface

The following schematic shows a typical setup for the IMX-6 module. If the system processor cannot update the IMX firmware, add a header on another IMX serial port so the firmware can be updated from an external computer. The reset line is not needed for typical use.

![IMX UART Interface](../images/interface_uart_imx6.svg)

### USB Interface

To use the USB interface, VUSB (pin 30) must be supplied with 3.0 V to 3.6 V (typically +3.3 V). If USB is not used, VUSB may be left floating.

### SPI Interface

The SPI interface is enabled by holding pin 10 low during startup.

![IMX SPI Interface](../images/interface_spi_imx6.svg)

### GNSS Interface

The following example shows how to interface the IMX with a GNSS receiver.

![IMX GNSS Interface](../hardware/images/gpx1_imx6_typical_app.svg)

## Manufacturing

### Soldering

The IMX-6 can be reflow soldered. See the [Reflow Information](reflow.md) page for details.

### Tape Packaging

IMX-6 modules are available in **cut tape** and **tape and reel** packaging. The following image shows the feed direction and the orientation of the IMX-6 module on the tape:

![IMX-6 Tape](images/IMX_Tape.png)

The feed direction to the pick-and-place machine is indicated by the location of IMX-6 pin 1. With pin 1 at the bottom of the tape, the tape feeds from the reel (to the right of the figure) toward the left.

The IMX-6 tape dimensions are shown in the drawing below:

<object data="https://docs.inertialsense.com/mechanical/Tape_and_Reel_IMX.pdf" type="application/pdf" width="700px" height="600px" >
    <embed src="https://docs.inertialsense.com/mechanical/Tape_and_Reel_IMX.pdf" type="application/pdf" />
</object>

<!-- ### Reels
The GPS-1 modules are delivered in quantities of 100 pieces on a reel. -->

## Hardware Design

### Recommended PCB Footprint and Layout

Place a single 100 nF ceramic decoupling capacitor close to IMX pins 21 and 22 (GND and Vcc). The capacitor should be on the same side of the PCB as the IMX, with no vias between the capacitor and the Vcc and GND pins. The default forward direction (X axis) is indicated in the PCB footprint figure and on the IMX shield. The forward direction can be reconfigured in software.

[Download PDF](https://docs.inertialsense.com/mechanical/IS-IMX-6.x_Dimensions_and_Pinout_IMX-6.pdf)

<object data="https://docs.inertialsense.com/mechanical/IS-IMX-6.x_Dimensions_and_Pinout_IMX-6.pdf" type="application/pdf" width="700px" height="560px" >
    <embed src="https://docs.inertialsense.com/mechanical/IS-IMX-6.x_Dimensions_and_Pinout_IMX-6.pdf" type="application/pdf" />
</object>

## Design Files

<img src="https://www.oshwa.org/wp-content/uploads/2014/03/oshw-logo.svg" width="100" align="right" />

Open source hardware design files, libraries, and example projects for the IMX-6 module are in the [Inertial Sense Hardware Design repository](https://github.com/inertialsense/IS-hdw) on GitHub. These include schematic and layout files for printed circuit board designs, and 3D STEP (`.step`) CAD models of Inertial Sense products for mechanical and circuit board design. The IMX-6 STEP model is [IMX-6.step](https://github.com/inertialsense/IS-hdw/blob/main/Products/IMX-6/IMX-6-1/3D_Model/IMX-6.step).

The product [datasheets](../../datasheets/datasheets.md) and [mechanical drawings](../../mechanical/mechanical_drawings.md) (dimensions and pinouts) are also available on this site.

### Reference Design Projects

The IG-2.1 circuit board project is a reference design that shows how to implement the IMX PCB module.

- [IG-2.1 module](https://github.com/inertialsense/IS-hdw/tree/main/Products/IG-2/IG-2-1)
