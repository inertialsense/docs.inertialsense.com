# Firmware Troubleshooting

Email [support@inertialsense.com](mailto:support@inertialsense.com) for assistance or to provide feedback on this user guide.

## Data Doesn't Look Right

If the EvalTool or SDK is from a different release than the firmware on the unit, there may be communication protocol issues. Keep the software and firmware at the same release. The EvalTool flags a protocol mismatch in the Settings tab.

## Bootloader Not Responding

Check the following:

- The input supply is at 3.3 V and clean, without noise.
- The serial connection is grounded (no floating grounds).
- The serial wires between the IMX module and the next active device (buffer, converter, or processor) are no longer than 1 meter when updating firmware.
- Reset or power cycle the IMX and run the firmware update within 30 seconds of the reset. IMX-5 bootloader versions v6g and earlier disable all UARTs if no handshake is received within 50 seconds of startup (see [Known Issues](../reference/bootloader.md#known-issues)). Resetting the IMX re-enables the UARTs for 50 seconds.

## Bootloader Update Fails the First Time

When updating the bootloader over the direct USB connection on the IMX module (pins 1 and 2) or on the EVB-2 (EVB USB connector), the serial port number changes when the device switches from application mode to bootloader update mode. This is expected. Select the new serial port and run the bootloader update a second time.

## System in AHRS Mode Despite Receiving GPS Messages

If the system reports AHRS mode while receiving GPS data, make sure the unit is not set to RTK rover mode, which can prevent the system from entering NAV mode.

## "IMX-5 Bricked" System Recovery

Assert the chip erase pin high (3.3 V) while booting (power cycle or reset) to erase all flash memory and put the IMX into ROM bootloader (DFU) mode. See [IMX-5 Chip Erase](../imx/troubleshooting/imx5_chip_erase.md).

!!! note
    The IMX bootloader times out and disables all UARTs (not USB) if the sync handshake is not received, which makes the IMX unresponsive over UART. To prevent this, do not interrupt the standard firmware update process. To recover, reset the IMX and apply the firmware update again within 30 seconds of the reset. See [Bootloader Known Issues](../reference/bootloader.md#known-issues).

After a chip erase:

1. Update the firmware using the standard procedure, including the application and bootloader firmware images.
2. Upload the IMU calibration.

## "GPX and IMX Bricked" System Recovery

Assert the boot mode pin high (3.3 V) while booting (power cycle or reset) to put the device into bootloader mode. Contact Inertial Sense customer support to establish bootloader communication with the device.

## "IMX (uINS) Bricked" System Recovery

A system can appear unresponsive and fail to communicate for several reasons. The following sections describe how to recover from these states.

!!! attention
    The only indication that the bootloader is running is the fading cyan module LED. No communication appears in the EvalTool or CLTool. **Attempt to update the firmware before performing a [chip erase](../imx/troubleshooting/imx5_chip_erase.md).**

!!! attention
    Hardware v3.1.3 and firmware IS_uINS-3_v1.2.1.0_b287_2017-09-17_103826.hex and older do not communicate and must be recovered using the [Recovery for Firmware v1.2.1.0](#recovery-for-firmware-v1210) instructions. Do not use the [chip erase](../imx/troubleshooting/imx5_chip_erase.md) procedure for this scenario.

### Stuck in Bootloader Mode

The bootloader may fail to complete a firmware update, which is indicated by the fading cyan status LED on the IMX module. This can happen when firmware version 1.7.1 is uploaded to an IMX with older bootloader firmware. The system then appears unresponsive in the EvalTool.

If the **bootloader is running** (fading cyan LED on the IMX module), follow these steps:

1. **Make sure the IMX firmware is running.** Skip this step if the EvalTool is communicating with the IMX firmware. Select the device serial port and update the firmware using [1.6.4](https://github.com/inertialsense/InertialSenseSDK/releases/tag/1.6.4) or earlier. While the bootloader is running, version information does not appear in the EvalTool. The next step does not work unless the EvalTool is communicating with the IMX firmware.
2. **Update the bootloader.** Use the EvalTool **Update Bootloader** button in the Settings tab to upload the latest [bootloader firmware](https://github.com/inertialsense/InertialSenseSDK/releases/tag/bootloader). A fading cyan LED on the IMX module indicates that the bootloader is running and ready for new firmware. **The bootloader can only be updated over Serial 0 or the native USB connection.**
3. **Update the firmware.** Use the EvalTool **Update Firmware** button to upload the [latest IMX firmware](https://github.com/inertialsense/InertialSenseSDK/releases).

If neither the bootloader nor the IMX firmware is running (solid LED or no LED on the IMX module), [contact us](mailto:support@inertialsense.com).

### Recovery for Firmware v1.2.1.0

Hardware v3.1.3 and newer with firmware IS_uINS-3_v1.2.1.0_b287_2017-09-17_103826.hex or older runs but does not communicate properly. This older firmware was not designed for the newer hardware and runs the processor at a slower speed, which shifts all predefined baud rates to nonstandard values. The symptom is an LED flashing to indicate processor activity while the module never communicates properly.

To recover communication with the system:

1. Install and run the [hotfix release 1.1.3 EvalTool](https://github.com/inertialsense/InertialSenseSDK/releases/download/1.1.3/EvalTool.Installer.r1.1.3.2018-06-08.221942.exe).
2. Select the special baud rate **560,000** in the EvalTool and open the serial port.
3. Update the firmware using any version **newer than** IS_uINS-3_v1.2.1.0_b287_2017-09-17_103826.hex.

The latest EvalTool, CLTool, SDK, and firmware can be used once the firmware has been updated on the module.

## Troubleshooting with EvalTool

### Units Not Connecting

If a unit does not connect to the EvalTool, verify that:

1. The baud rate is the same as when the COM port last opened correctly.
2. The LED on the unit is not solid white, flashing white, or solid red. These indicate a failure loading the bootloader (see the hardware pages for full LED descriptions).
3. If you are using a USB 3.0 connection, the COM port can take longer to appear than with USB 2.0.
4. The unit appears in the computer's Device Manager. If it does not, you may have an FTDI driver issue. To install the FTDI driver on Windows, download it from:
    - FTDI USB driver installer: <https://ftdichip.com/wp-content/uploads/2023/09/CDM-v2.12.36.4-WHQL-Certified.zip>
    - Drivers without an installer: <http://www.ftdichip.com/Drivers/D2XX.htm>

## Downgrading IMX to 1.8.x Firmware

To downgrade the IMX firmware to version 1.8.x (or older):

1. Make sure the IMX is running 1.9.x (or newer) firmware.

2. Send the system commands `SYS_CMD_MANF_UNLOCK` and `SYS_CMD_MANF_DOWNGRADE_CALIBRATION` to the IMX to downgrade the IMU calibration and put the system into bootloader update mode. Use the EvalTool, CLTool, or SDK.

   1. **EvalTool** (version 1.9.1 or later): use the firmware **Downgrade** button (Settings > General > Factory > Downgrade).

   2. **CLTool** (version 1.10 or later): use the option `-sysCmd=1357924682` to send the downgrade command. The CLTool sends the unlock command first.

      ```bash
      ./cltool -c /dev/ttyACM0 -sysCmd=1357924682
      ```

      **Alternate CLTool method**: use the option `-edit 7` to edit `DID_SYS_CMD` and send the downgrade command:

      ```bash
      ./cltool -c /dev/ttyACM0 -edit 7
      ```

      Use `w` and `s` to move the cursor up or down (arrow keys do not work) and Enter to submit the new value. The `invCommand` value is the bitwise inverse of the command and is required to validate it. The `command` value changes to zero when the IMX accepts the `command` and `invCommand` values.

      Send the manufacturing unlock command:

      ```
      command = 1122334455
      invCommand = 3172632840
      ```

      Send the downgrade command:

      ```
      command = 1357924682
      invCommand = 2937042613
      ```

3. Verify that the IMX has rebooted into bootloader update mode. The host serial port disappears and reappears. In this mode the IMX does not support normal DID binary or NMEA communication, but is ready for a bootloader update.

4. Update the bootloader and firmware using the 1.8.x EvalTool, CLTool, or SDK. Use bootloader v5d (or older) with the 1.8.x firmware.

### Chip Erase Downgrade

The process above using `SYS_CMD_MANF_DOWNGRADE_CALIBRATION` is recommended because it does not require reloading the IMU calibration. An alternative method to downgrade the IMX to 1.8.x firmware is:

1. Chip erase the IMX.
2. Load the v5b (or older) bootloader and 1.8.x (or older) firmware using the 1.8.x EvalTool, CLTool, or SDK.
3. Restore the IMU calibration.

## Firmware 1.7.6 RTK Base GPS Raw Workaround

If the rover reports base raw errors (bottom right of the EvalTool), or the differential age in `DID_GNSS1_RTK_POS_REL` (Data Sets tab) keeps increasing, the base may be affected by a firmware 1.7.6 bug. Try this workaround:

1. In the Settings tab, open the base serial COM port.
2. In the Data Logs tab, select **PPD** from the RMC Presets drop-down.
3. Leave the COM port open on the base.
4. Check whether the rover still reports raw errors.

