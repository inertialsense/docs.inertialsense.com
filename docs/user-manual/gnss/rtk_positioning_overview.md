# RTK Precision Positioning

## Overview

Real-time kinematic (RTK) is a precision satellite positioning technique that uses a base station to transmit corrections to a receiver. The Inertial Sense RTK solution provides centimeter-level position accuracy.

To use RTK, a base station, a rover (receiver), and a method to send corrections from the base to the rover are required.

![RTK system diagram](images/RTKDiagram.png)

See the [multi-band GNSS](../imx/gnss-aiding/imx_gnss_ublox.md#evb-2-to-zed-interface) section for details on using the multi-frequency ZED-F9 GNSS receiver.

## RTK Hardware Setup

### Base Station Options

Any of the following can be used as an RTK base station. All Inertial Sense base station options require a GPS antenna.

<!-- - **Inertial Sense EVB 2** - Sends corrections using the onboard 915 MHz radio, the onboard WiFi module, either serial port, or USB. -->

<!-- (access point mode or over an existing network/hotspot). -->
<!-- (up to several km line-of-sight) -->

- **Inertial Sense IMX module, EVB-1, or Rugged** - Sends corrections on either serial port or USB that can then be forwarded to a rover using a communication method of choice.

- **Third-party base station** - for example, an Emlid Reach receiver.

- **Public NTRIP caster** - for example, a CORS network.

### Rover Options

The following can be used as the RTK rover:

- **Inertial Sense Rugged** - Can receive corrections via either serial port or USB.

### Base to Rover Communication

1. **Direct serial** - USB, RS232, RS422/485, or TTL passes corrections from the base to the rover.
2. **Radio link** - For example, a Digi XBee radio sends RTK corrections. Other links such as Bluetooth may also work for the application.
3. **NTRIP** - Transmits RTK correction data over the internet. To receive messages with NTRIP, the user supplies a URL, port number, and mount point, and often a username and password.
4. **TCP/IP** - Communicates directly between computers. To receive messages using TCP/IP, the address (IP address or DNS name) of the base that transmits the corrections must be supplied.

## How to Know RTK is Working

### Using the EvalTool

1. Connect the IMX rover to a computer running the EvalTool. Open the unit's COM port in **Settings > Serial Ports**.
2. Navigate to **Settings > RTK**.
3. In the Status section, RTK operation can be verified in three ways:
   - The Status field shows Single at first. Over several minutes, it changes to Float and then Fix.
   - The Differential Age increments and resets to zero about every second. This shows that the rover is receiving base messages.
   - Accuracy H, V shows a large value at first, which decreases as the system acquires RTK fix. In RTK fix, it averages about ±0.08 m (H) and ±0.14 m (V).

![EvalTool RTK](images/how_to_know_rtk_is_working.png)

### Using the CLTool

1. Connect the IMX rover to a computer running the CLTool.
2. Include the `-presetPPD` argument in the CLTool command.
3. Observe the RTK status in the `DID_GNSS1_RTK_POS` message. It shows Single at first and, over several minutes, changes to Float and then Fix.

## RTK Fix Status

### LED Indicators

The LEDs on the IMX indicate RTK fix status.

| LED Behavior                       | Status            | Description                          |
| ---------------------------------- | ----------------- | ------------------------------------ |
| ![RTK_Float](images/RTK_Float.png) | 3D Fix, RTK Float | Accuracy improved to ~1 m            |
| ![RTK_Fix](images/RTK_Fix.png)     | RTK Fix           | Accuracy improved to ~3 cm           |

### RTK Positioning Valid Flags

The RTK fix status is indicated by the INS and GPS status flags.

```c++
// INS status
INS_STATUS_NAV_FIX_STATUS(DID_INS_1.insStatus) == GNSS_NAV_FIX_POSITIONING_RTK_FIX

// GPS status
DID_GNSS1_POS.status & GNSS_STATUS_FLAGS_GNSS1_RTK_POSITION_VALID
```

In the EvalTool INS tab, the RTK-Pos indicator turns purple when RTK fix is achieved.

<center>

![RTK fix in EvalTool](images/rtk_position_fix.png)

</center>

### Progress and Accuracy

The ambiguity resolution ratio, `arRatio`, indicates the progress of the solution and ranges from 0 to 999. Values above 3 typically indicate progress toward RTK fix.

```c++
DID_GNSS1_RTK_POS_REL.arRatio    // Ambiguity resolution ratio
```

The `DID_GNSS1_RTK_POS_REL` status can be monitored in the EvalTool GPS tab.

<center>

![RTK status in EvalTool](images/rtk_position_status.png)

</center>

## RTK Base Messages

The IMX RTK solution accepts both RTCM3 and u-blox raw GNSS base correction messages. See the [RTK Base](rtk_base.md) or [NTRIP](rtk_ntrip.md) pages for details on using base stations.
