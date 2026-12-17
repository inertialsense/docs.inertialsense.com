# GNSS Troubleshooting

## Antenna Baseline

The separation between GNSS antennas (baseline distance) affects the accuracy and fix time of the solution. A typical dual-GNSS heading fix time is 60–90 seconds with a 1 m baseline. Baselines shorter than 1 m reduce heading accuracy and increase the time to fix, but a 0.35 m baseline should not cause an extremely long fix time.

**Test:** increase the antenna baseline to 0.5 m or more during initial testing.

## Satellite CNO Strength, RFI, and EMI

Check the satellite CNO (signal strength). The mean CNO should ideally be above 38–40 dB-Hz. A lower value can indicate RF interference (RFI) or electromagnetic interference (EMI). The CNO is shown in the EvalTool GNSS tab and in the `DID_GNSS1_POS` message.

![Dual GPS EvalTool](../images/DualGNSS_EvalTool.png)

**Test:** power off parts of the system while the IMX is running. You can also connect the IMX to a separate computer, so that the rest of the system can be powered off completely while the IMX keeps running. Watch the GPS CNO during each change.

## USB Interface

USB 3 is known to interfere with wireless and GNSS systems, and is the most common source of interference. Properly shielded cables or signal filters can address this.

**Test:** disable USB 3, digital buses, or switching supplies and observe the satellite CNO. The mean CNO should be near or above 40 dB-Hz.

## Antenna Ground Planes

The ground planes should be adequately sized. Larger ground planes help, but ground plane size is generally not the root cause of poor performance. Separate and common ground planes are both acceptable.

**Test:** double the ground plane below the antenna. A simple sheet of metal placed below the antenna is sufficient.

## Antenna Cable Ground Loops

The GNSS antenna cable can form an electrical loop and cause interference.

**Test:** make sure cables do not loop back and are not bundled. If possible, shorten cables to the minimum required length. Monitor the GPS CNO before and after.

## Local Interference

Objects close to the GNSS antennas can act as multipath surfaces that reflect GNSS signals onto the antennas. Make sure no objects are near the antennas above the antenna plane.

## Antenna Orientation

Heading is more accurate when the GNSS antennas have the same orientation (point the same way). Rotate one or both GNSS antennas so the coax cables exit in the same direction on each antenna.

|                           Mismatch                           |                            Match                             |                            Match                             |
| :----------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
| ![Mismatched antenna orientation](../gnss/images/dual_gnss_antennas_rel_orientation_bad.png) | ![Matched antenna orientation](../gnss/images/dual_gnss_antennas_rel_orientation_good.png) | ![Matched antenna orientation](../gnss/images/dual_gnss_antennas_rel_orientation_good2.png) |