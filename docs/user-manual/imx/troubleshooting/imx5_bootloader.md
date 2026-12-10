# IMX-5 Bootloader

## Windows USB Device Driver

On Windows, updating the IMX-5 bootloader firmware (not the IMX-5 application firmware) can fail if the wrong device driver is installed. The following instructions show how to install the correct driver using the **Zadig generic USB driver installer**.

### Steps to Update IMX Windows Device Driver

When updating the bootloader, the IMX-5 switches to ROM bootloader mode and communicates using the DFU protocol over USB. In this mode, the device appears in the Windows Device Manager as `STM32 BOOTLOADER`. It appears only while the IMX-5 is in ROM bootloader mode and connected over USB, not during normal operation.

**Step 1 - Uninstall the old device driver** - Right-click the `STM32 BOOTLOADER` device and select **Uninstall device**.

!!! note
    To see the device in the Device Manager, the IMX-5 must be connected over USB and in ROM bootloader mode. Run the firmware update with the bootloader **Force Update** option to put the IMX-5 in ROM bootloader mode.

!!! note
    With an incorrect device driver, the `STM32 BOOTLOADER` device appears under `Universal Serial Bus Controllers`. With the correct driver, it appears under `Universal Serial Bus Devices`.

![Remove Device Driver](images/dfu_device_driver_uninstall.png)

Delete the old driver files by selecting the **Attempt to remove the driver for this device** or **Delete driver files** checkbox, and click **Uninstall**.

![Remove device driver dialog](images/dfu_device_driver_uninstall_dialog.png)

**Step 2 - Install the new device driver** - Download and run the [Zadig USB driver installer](https://zadig.akeo.ie/), which detects the device that needs a driver. The `STM32 BOOTLOADER` device must appear in the Windows Device Manager for this to work. With no driver installed, the `STM32 BOOTLOADER` device appears under **Other devices**.

![Other devices](images/dfu_device_driver_other_devices.png)

In Zadig, select update online and make sure `STM32 BOOTLOADER` is selected in the top drop-down menu. `WinUSB *=*v(6.1...` should appear in the driver list. Click **Install Driver** and wait about one minute for the process to finish.

![Zadig USB Device Installer](images/zadig_usb_device_installer.png)

When the driver is installed correctly, the `STM32 BOOTLOADER` device appears in the Device Manager under **Universal Serial Bus devices**.

![STM32 BOOTLOADER in Device Manager](images/dfu_device_driver_stm32_bootloader.png)

Run the firmware update to test the newly installed device driver.

!!! note
    The negotiation at the start of the IMX-5 bootloader update can be interrupted if the IMX-5 receives data on ports other than the one used for the update (for example, from a connected GPS receiver). If this happens, the update fails but can be run again. To complete the bootloader update in one attempt, turn off data streaming into the other IMX ports.

