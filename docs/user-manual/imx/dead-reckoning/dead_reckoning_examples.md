# IMX Dead Reckoning Examples

Dead reckoning calculates the current position of a moving object from a previously determined position (fix) and estimates of speed, heading, and course over the elapsed time. Knowledge of the vehicle's kinematic constraints (for example, wheels on the ground) is applied to reduce drift and improve the position estimate.

The IMX dead reckoning capability estimates position for extended periods during GNSS outages. RTK GNSS is used in these examples.

The following examples show dead reckoning on a test car, without wheel sensors. The dead reckoning position is the yellow "INS" line and the GNSS position is the red "GNSS" line.

------

## Parking Lot Simulated GNSS Outage

In this example, a GNSS outage was simulated by disabling GNSS fusion into the INS Kalman filter (EKF) with the **Disable Fusion - GPS1** option in the EvalTool General settings. Because the GNSS receiver kept its fix, the GNSS position serves as truth for comparison with the dead reckoning solution.

Dead reckoning duration:  **30 seconds**, **605 meters**

Max position error:  **2.5 meters**, **0.4% drift**

![Simulated GNSS outage](images/dead_reckoning_sim_outage.svg)

The car starts and ends the drive at the bottom right corner of the image. The numbered path segments show the order of travel. GPS fusion was disabled in the middle of path segment 5.

![Simulated GNSS outage, detail](images/dead_reckoning_sim_outage_zoom.svg)

When GNSS fusion is re-enabled, the INS position error is corrected and the INS position jumps back onto the GNSS position. The error between the dead reckoning position and the GNSS position was 2.5 m.

------

## Multi-Level Parking Garage

In this example, the test vehicle drove in and out of a parking garage. It started outside with GNSS fix, entered the garage (losing GNSS fix), drove up one level, parked, and then drove back down and out of the garage, where GNSS fix was regained.

Dead reckoning duration:  **105 seconds**, **349 meters**

Exit position error:  **~2 meters**, **0.6% drift**

![Parking garage, isometric view](images/dead_reckoning_garage_iso.svg)

The outside parking lot, where the test vehicle started and ended, is shown above. GNSS fix was lost on entering the garage and regained several seconds after exiting.

![Parking garage, top view](images/dead_reckoning_garage.svg)

In the top view of the parking garage above, the loss of GNSS fix inside the garage appears as erratic deviation of the red line. The dead reckoning (INS) position, the yellow line, matches the driven path.

![Parking garage exit, detail](images/dead_reckoning_garage_zoom.svg)

GNSS fix was regained about 20 meters after exiting the garage, just before parking at the top right corner of the outside lot. The orange dotted line is the true position, the red line is the GNSS position, and the yellow line is the dead reckoning (INS) position. GNSS fix occurs where the red GNSS line jumps onto the orange truth line. On exiting the garage, the position error was approximately 2 meters after 105 seconds of dead reckoning.

------

## Conclusion

Without wheel sensors, IMX dead reckoning estimated position to within ~3 m over 100 seconds of typical parking lot driving.

<a href="https://inertialsense.com/"><center>

![Inertial Sense logo](../../images/IS_LOGO_BLACK_F03.svg)

</center></a>

