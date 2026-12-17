# GPX Configuration

## Disable VCC_RF

The VCC_RF output (GPX pin 16) used to power active GNSS antennas can be disabled by setting bit `GPX_SYS_CFG_BITS_DISABLE_VCC_RF` (0x00000001) in `DID_GPX_FLASH_CFG.sysCfgBits`.

## Disable PPS Output

The GNSS1 and GNSS2 PPS outputs (GPX pins 30 and 21) can be disabled by setting bit `GPX_SYS_CFG_BITS_DISABLE_PPS_OUTPUT` (0x00000004) in `DID_GPX_FLASH_CFG.sysCfgBits`, or by setting the CBOR parameter `CONFIG_GNSS.timeSync.ppsOutputEnabled` to false. The GPX otherwise operates normally: GNSS solutions, RTK and all serial output are unchanged.

- The receivers stop generating the pulse, and each PPS pin stays at its idle level, as it does before a receiver has a time fix. The pins are not tri-stated.
- Changing the setting reinitializes both GNSS receivers, so GNSS output pauses briefly while they restart. No GPX reset is needed. The setting is stored in flash and applied at every startup.
- A device that takes its time synchronization from the GPX PPS, such as an IMX with GNSS PPS input enabled in `DID_FLASH_CONFIG.ioConfig`, reports no PPS while the output is disabled.
- The GPX does not report the missing-PPS hardware status bits (`GPX_HDW_STATUS_ERR_NO_GNSS1_PPS`, `GPX_HDW_STATUS_ERR_NO_GNSS2_PPS`) while the output is disabled.
