# Platform Configuration

`DID_FLASH_CONFIG.platformConfig` specifies the IMX carrier board type and its configuration, which determines the I/O specific to the platform (carrier board). Platform configuration values are defined by `enum ePlatformConfig` in the SDK [data_sets.h](https://github.com/inertialsense/inertial-sense-sdk/blob/main/src/data_sets.h).

## Platform Type

The platform type can be set in the EvalTool General Settings and GPS Settings tabs. Setting it in the EvalTool also sets the GPS source, type, and timepulse pin for the selected platform.

![Platform Selection](images/platform_gps_settings.png)

## I/O Presets

The RUG-3 pin assignments are configured in software with the `PLATFORM_CFG_PRESET_MASK` bits of `DID_FLASH_CONFIG.platformConfig`. `PLATFORM_CFG_TYPE` must be set to one of the RUG-3 types to enable I/O presets on the RUG-3. The RUG-3 main connector pin numbers are listed in parentheses in each I/O preset.

![RUG-3 I/O Presets](images/platform_rug3_presets.png)
