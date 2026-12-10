# IMX-5 Bootloader

The IMX-5 bootloader is embedded firmware stored on the IMX that updates the IMX application firmware.

## Application Firmware Update

The IMX firmware update works as follows:

- **Bootloader Enable**: at the start of the firmware update, the IMX is sent a "bootloader enable" command that reboots the processor into bootloader mode.
- **Handshake Sequence**: five consecutive sync characters (`U`), spaced 10 ms (minimum 5 ms) apart, are sent to the IMX to select a port and close all other ports to prevent interference.
- **Application Enable**: the IMX reboots into application mode only after a valid firmware upload has completed.

## Bootloader Update

The bootloader occasionally needs to be updated for new functionality. The bootloader is checked and updated when new firmware is loaded. To update the IMX bootloader and firmware:

1. **Make sure the IMX firmware is running.** If the EvalTool is communicating with the IMX firmware, skip this step. If the bootloader is running but the firmware is not, version information does not appear in the EvalTool and the LED fades cyan.
2. **Select the baud rate.** Select a slower baud rate (e.g., 115,200 or 230,400) for systems with known baud rate limits.
3. **Update the bootloader and firmware.** Use the EvalTool **Update Firmware** button in the Settings tab to upload the latest [bootloader](https://github.com/inertialsense/InertialSenseSDK/releases/tag/bootloader) and the latest firmware. **The bootloader can only be updated over Serial 0 or the native USB port.**

## Known Issues

- **UART 50 s disable** (version v6g and earlier, fixed in v6h): all UARTs are disabled if no handshake sequence is received within 50 seconds of the bootloader start. The USB port is not closed when no handshake is received. Update the bootloader to v6h or later.
