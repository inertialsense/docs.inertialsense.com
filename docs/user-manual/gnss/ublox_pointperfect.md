# Using u-blox PointPerfect L-band Corrections

The IMX-5 can receive corrections from the u-blox D9S device, which provides L-band corrections through the u-blox PointPerfect service. **PointPerfect IP-based corrections are not supported; only L-band corrections are.**

## Firmware Update

L-band corrections require F9P firmware HPG 1.32 or later, available from the F9P downloads page on the u-blox website.

To check your firmware version, follow these steps:

1. Open the Inertial Sense EvalTool.
2. Navigate to the Data Sets tab.
3. Select `DID_GNSS1_VERSION` (or `DID_GNSS2_VERSION`).
4. The firmware version is displayed in `extension[1]`, for example `FWVER=HPG 1.12`.

To update the firmware on the F9P, follow these steps:

1. Open the Inertial Sense EvalTool.
2. Navigate to the Data Sets tab and select `DID_SYS_CMD` from the sidebar (see the image below).
3. Set `command` to `12` and `invCommand` to `-13` to enable passthrough to GNSS1 (set `13` and `-14` for GNSS2).
4. Close the serial port (Settings tab).
5. Open the device in u-blox u-center (tested with u-center 22.07).
6. Update the firmware in u-center following the u-blox instructions, with the baud rate set to 921600.

![EvalTool DID_SYS_CMD passthrough setting](images/evalPass.png)

## Configuration of the F9P

By default, the IMX-5 updates settings on the F9P at startup. The IMX:

- Configures the frequencies and constellations used in the solution.
- Sets CFG-SPARTN to use L-band corrections. IP corrections are not supported through the IMX-5 because they use a different protocol.

The IMX passes some UBX messages through transparently. In the mode shown below, the IMX passes the following messages:

- RXM-SPARTN (from F9P)
- RXM-SPARTNKEY (to/from F9P)
- RXM-PMP (to F9P)
- CFG-* (bidirectional)

![EvalTool rover settings for L-band corrections](images/roverSettings.png)

For L-band, corrections are sent as UBX-RXM-PMP messages. No additional IMX configuration is needed to switch between these messages and RTCM3; either works. Using them together has not been tested; contact u-blox if you are considering it.

To set the SPARTNKEY message, use u-center or send the message specified in the HPG 1.32 manual to the IMX. SPARTNKEY messages are passed through the IMX.

Other F9P settings can be accessed using the serial passthrough mode used for firmware updates, or with the settings under the **RTK Base** tab that pass through all u-blox messages.

Corrections can be forwarded through the EvalTool using its **Correction Input** section. See the screenshot above for an example configuration.
