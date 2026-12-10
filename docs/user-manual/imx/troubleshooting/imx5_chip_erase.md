# IMX-5 Chip Erase

For assistance, or to provide feedback on this guide, email [support@inertialsense.com](mailto:support@inertialsense.com).

### Steps for Chip-Erase Recovery

!!! warning
    CHIP ERASE (Reserved (CE) pin 17) erases all flash memory, including firmware, settings, and calibration. Use CHIP ERASE only as a last resort, if the steps for [Stuck in Bootloader Mode](../../troubleshooting/firmware.md#stuck-in-bootloader-mode) fail and there is no other way to recover communication.

!!! important
    If this step is necessary, please notify support@inertialsense.com so that we can track the cause of the failure and provide any necessary support.

!!! note
    With IMX-5 bootloader v6h and later, pin 17 only puts the IMX into ROM bootloader mode. It does not erase flash memory, so the calibration is preserved.

#### IMX Chip Erase Pad

On the IMX-5, CHIP ERASE is triggered when +3.3 V (available on pin 22) is applied to the chip erase (CE) pin 17 during startup from a power cycle or reset.

![Module Chip Erase Pin](../../images/module_chip_erase.png)

<center>**Connect +3.3V to pin 17 (CE) while power cycling the IMX to chip erase IMX.**</center>

#### EVB-2 Chip Erase Pads

![EVB-2 Chip Erase Pads](../../images/evb2_chip_erase.png)

<center>**Short R25 pads together to chip erase IMX.
    <br>Short R53 pads together to chip erase EVB-2.**</center>

#### Rugged Chip Erase Pads

The chip erase pads on the Rugged-3 are a pair of 0402 SMT pads labeled "ERASE". Shorting them applies +3.3 V to IMX chip erase pin 17. Cycle the power while the pads are shorted to chip erase the IMX-5.

![Rugged-3 Chip Erase Pads](../../images/rug3_chip_erase_cad.jpg)

![Rugged chip erase pads](../../images/rug_chip_erase.jpg)

<center>**Short "ERASE" pads together and reset to chip erase.**</center>

#### Restore Firmware

1. **Power on system**
2. **Record your IMX serial number** - If you can read the serial number, record it for reference. Older firmware versions store the serial number where chip erase erases it; newer versions store it where chip erase does not.
3. **Chip erase the IMX** - Assert chip erase (Reserved (CE) pin 17) on the IMX for longer than 100 ms by connecting it to +3.3 V, which is available on pin 2 of all EVB headers. **Warning:** CHIP ERASE erases all flash memory (including firmware, settings, and calibration). Use it only as a last resort, if there is no other way to recover communication.
4. **Reset the system**
5. [**Enable EvalTool Internal Mode**](#enable-evaltool-internal-mode) - This exposes the "Manufacturing" tab used to upload calibration data.
6. **Restore the application and bootloader firmware** - Use the **Update Firmware** button in the EvalTool Settings tab to load the [bootloader firmware](https://github.com/inertialsense/InertialSenseSDK/releases/tag/bootloader) and [IMX firmware](https://github.com/inertialsense/InertialSenseSDK/releases). 

#### Enable EvalTool Internal Mode

EvalTool internal mode provides access to the EvalTool Manufacturing tab, which is used to restore serial numbers and calibration data.

1. Close the EvalTool.
2. In a text editor, change the value of `DBGINT` to 99 (`"DBGINT": 99,`) in the settings file `C:\Users\[USERNAME]\Documents\Inertial Sense\settings.json`.
3. Restart the EvalTool and verify that "[INTERNAL MODE]" appears in the title bar.

#### Restore Sensor Calibration

[Contact Inertial Sense](mailto:support@inertialsense.com) with your unit serial number to request the sensor calibration for your unit. Use the EvalTool to upload the sensor calibration to the unit.

1. Make sure the EvalTool is in [internal mode](#enable-evaltool-internal-mode), which provides access to the Manufacturing tab.
2. Make sure the unit is communicating with the EvalTool.
3. Upload the calibration data: **EvalTool > Manufacturing tab > Load** (next to the **System Test** button).
4. Verify that "TC Pts" (the number of calibration points, just below the **Load** button) changes from "0,0" to two numbers larger than 12 (e.g., "18,18").
5. Reset the unit.
6. **Run the built-in test** - Click the **Built-In Test** button in the EvalTool INS tab and verify that the test passes.
7. **Verify the IMU output** - Place the unit on a flat, level surface. In the EvalTool Sensor tab, verify that the gyro rates are near zero, the accelerometer X and Y axes are near zero, and the accelerometer Z axis is near -9.8 m/s² (gravity).
