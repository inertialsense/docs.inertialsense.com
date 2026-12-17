# World Magnetic Model (WMM)

The World Magnetic Model (WMM) is a mathematical model that represents the Earth's magnetic field. It is developed by the National Centers for Environmental Information (NCEI) and the British Geological Survey (BGS) and is updated every five years to account for changes in the Earth's magnetic field.

The IMX-5 uses an onboard WMM to estimate the magnetic declination, the angle between magnetic north and true north.

## Enabling WMM Declination

The WMM declination is enabled by setting bit `SYS_CFG_BITS_MAG_ENABLE_WMM_DECLINATION` in `DID_FLASH_CONFIG.sysCfgBits` on the IMX-5. In the EvalTool, check the **Enable WMM Declination** option in the **Settings > General** tab.

![Enable WMM declination in EvalTool](./images/wmm_enable_evaltool.png)

## Using WMM Declination

When enabled, the magnetic declination is computed from the current position of the IMX-5. The current declination is reported in `DID_INL2_STATES.magDec`.

### AHRS Mode

In AHRS mode, when no GPS position has been available, the reference position (`DID_FLASH_CONFIG.refLla`) is used to initialize the IMX position and WMM declination. Set `refLla` for the WMM to produce the correct declination.

### Nav Mode

When GPS is available and the IMX is in GNSS-aided navigation mode (Nav mode), the WMM declination updates continuously as the position changes.

