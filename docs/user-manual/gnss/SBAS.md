# Using u-blox SBAS Corrections

u-blox F9P receivers can be configured to use SBAS corrections.

## Firmware Update

SBAS corrections require F9P firmware HPG 1.32 or later, available from the F9P downloads page on the u-blox website. To update the firmware on the F9P, follow these steps:

1. Open the Inertial Sense EvalTool.
1. Navigate to the Data Sets tab and open `DID_SYS_CMD` from the sidebar (see the image below).
1. Set `command` to `12` and `invCommand` to `-13` to enable passthrough to GNSS1 (set `13` and `-14` for GNSS2).
1. Close the serial port (Settings tab).
1. Open the device in u-blox u-center (u-center 22.07).
1. Update the firmware in u-center following the u-blox instructions, with the baud rate set to 921600.

![EvalTool DID_SYS_CMD passthrough setting](images/evalPass.png)

## Configuration of the F9P

With HPG 1.32 firmware installed on the F9P, SBAS can be enabled using the constellation selection described on the [GNSS Constellations](gnss_constellations.md) page.
