# Interference Considerations

Electrical interference or noise can couple into the Inertial Sense module as electromagnetic interference (EMI) through the air, or by conduction through wiring. Interference can enter at:

- EMI at the GPS antenna.
- EMI at the IMX module.
- EMI conducted through the power supply or I/O lines.

Common sources of noise and interference are digital lines, USB 3.x, and noisy power supplies.

## Detecting Interference

To detect interference coupling into the Inertial Sense module, compare its noise figures with those of a stock EVB demo unit using the following steps. If both checks pass, no noise is being coupled into the module. Multiple modules can be connected to the EvalTool at the same time to compare noise.

1. **Evaluate the IMU.** Make sure the unit is stationary (on a table or other non-moving surface) and free of vibration. Watch the standard deviation columns labeled "σ" in the EvalTool Sensors tab. They show the noise level over the past 5 seconds, so the device must be completely still for 5 seconds for an accurate reading. Compare this figure between the integrated module and the EVB demo unit.
2. **Evaluate GPS sensitivity.** With a clear view of the sky, monitor the satellite signal strength in the `DID_GNSS1_POS.cnoMean` field in the EvalTool Data Sets tab, or in the EvalTool GPS tab. Check that the CNO values of the integrated module and the EVB demo unit are about the same.

## Interference Mitigation

The best solution is to stop the emitted or conducted noise at its source. If the source cannot be eliminated, consider the following methods, depending on the cause of the interference:

- **GPS antenna location**: place the GPS antenna at the top of the vehicle, clear of obstructions and away from noise sources such as motors, processors, USB cables, and digital devices. USB 3.x generates significant EMI that interferes with GPS. Shielding and [inline USB filters](https://www.amazon.com/AudioQuest-Jitterbug-USB-Filter/dp/B00YTA78FW) on USB 3.x reduce EMI and mitigate GPS interference. Symptoms of GPS interference include low CNO, long times to lock, and loss of lock.
- **GPS antenna ground plane**: a 2–3 in (50–75 mm) diameter metal ground plane below the GPS antenna improves the CNO and sensitivity, which helps in noisy environments. To test the concept, place any scrap metal or PCB below the GPS antenna (no electrical grounding is required). The ground plane can have holes to reduce weight and aerodynamic effects.

    ![GPS antenna ground plane](../images/gps_antenna_ground_plane2.jpg)

- **Shielding around the Inertial Sense module**: shielding further prevents EMI from reaching GPS-sensitive circuitry on the module.
- **Digital signals**: follow best practices for current return paths for both common-mode and differential-mode signals. Customers have resolved GPS interference caused by USB 3.x using shielding and inline USB filters.
- **Power supply filtering**: may be necessary on systems with significant digital noise. LC or similar filters can be added inline between the power supply and the IMX supply input (Vcc). Common switching (buck) voltage regulators are suitable for the IMX module without additional filtering.

Contact [support@inertialsense.com](mailto:support@inertialsense.com) if you need further support.

## Magnetic Interference

Magnetic interference can degrade IMX magnetometer performance when the IMX is surrounded by steel or other ferrous material, or is near motors, motor drivers, or other electronics that cause EMI. The interference is visible in the magnetometer output, the magnetometer status, and the INS heading. To test for it, keep all components fixed in place, and observe the following while powering and actuating each interference source:

- **Magnetometer output** should remain constant (EvalTool Sensors tab).
- **Magnetometer status** should remain good and not indicate interference (EvalTool INS tab, "Mag used": green = fused, yellow = fused with interference or bad calibration).
- **INS heading** (yaw) should not drift or change (EvalTool INS tab, "Yaw").

If any of these is affected during the test, the system may produce incorrect magnetometer and heading values.

## Mechanical Vibration

The system accuracy may degrade in the presence of mechanical vibrations that exceed 3 g of acceleration. Empirical data shows degradation at approximately 100–150 Hz. Adding **vibration isolation** to the mount may be necessary to reduce the vibrations seen by the product and to improve accuracy.

## Temperature Sensitivity

The system compensates for temperature drift in typical operation. Rapid hardware temperature changes can degrade the accuracy of the IMU calibration, GPS position, and INS estimate. Rapid temperature change can be caused by direct exposure to wind, sun, and other elements.
