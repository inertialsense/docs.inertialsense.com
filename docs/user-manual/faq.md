# Frequently Asked Questions

## What is a Tactical Grade IMU?

An inertial measurement unit (IMU) is classified as "tactical grade" when the in-run bias stability (IRBS) of its gyroscopes is between 0.5 deg/hour and 5 deg/hour. The IRBS represents the IMU stability under benign conditions (ideal integration time, stable temperature, and no motion).

IEEE-STD-952-1997 defines IRBS as the minimum of the Allan deviation curve. The following plot shows the gyro Allan deviation of multiple IMX tactical-grade IMUs.

![IMX-6 gyro Allan deviation](imx/performance/images/imx6_gyro_adev.png)

## What is Inertial Navigation?

Inertial navigation estimates position, velocity, and orientation (roll, pitch, heading) by integrating gyro and accelerometer data from an IMU to continuously calculate a dead reckoning solution. The inertial sensors are supplemented by other sensors such as GPS, an altimeter, and a magnetometer. Inertial navigation is commonly used on moving vehicles such as mobile robots, ships, aircraft, submarines, guided missiles, and spacecraft.

## What does an Inertial Navigation System (INS) offer over GPS alone?

**Dead Reckoning** - An inertial navigation system (INS) integrates IMU data to dead reckon (estimate position and velocity) between GPS updates and during GPS outages.

**Higher Data Rates** - Typical GPS receiver data rates range from 1 Hz to 20 Hz, whereas an INS such as the IMX outputs data at up to 8 kHz.

**Signal Conditioning** - An INS filters out noise in the GPS data and provides a smoother, more continuous data stream.

**Orientation Data** - By fusing inertial data with GPS data, an INS observes the orientation (roll, pitch, and heading) of the system regardless of its motion or direction of travel. A GPS receiver with one antenna can measure direction of travel (ground track heading) but cannot estimate vehicle roll, pitch, or heading.

## Our Sensors - IMU vs AHRS vs INS

**Inertial Measurement Unit (IMU)** - Uses gyros and accelerometers to measure angular rate and linear acceleration.

**Attitude and Heading Reference System (AHRS)** - Adds sensor fusion of IMU and magnetometer data to estimate orientation (roll, pitch, and heading).

**Inertial Navigation System (INS)** - Adds sensor fusion of IMU, GPS, magnetometer, and barometer data to estimate orientation, velocity, and position.

### I have my own GPS system and only need raw motion data. Which sensor is for me?

If you have your own filters and need raw data for measuring motion, the **IMU** is the best option. It provides calibrated temperature, 3D acceleration (accelerometer), 3D magnetic field (magnetometer), and 3D angular rate data.

### Which sensor will also provide attitude (roll/pitch/yaw) and heading data?

The **AHRS** has all the capabilities of the IMU plus roll, pitch, and yaw output. It fuses IMU data with the direction of Earth's gravity to estimate orientation, which suits applications such as a robotic arm or an indoor floor cleaner.

### I need geographic position data. Which sensor contains a GPS?

The **INS** adds one or more GPS receivers to the AHRS. It fuses the data from all of its sensors to give a more accurate and complete estimate of the vehicle's state, including geographic position.

### What do I need to get started?

We recommend starting with a development kit. It includes the components needed to simplify testing and integration: the sensor you selected, the necessary cable and antennas, the firmware and software, and 3-5 hours of complimentary engineering support from Inertial Sense engineers.

Inertial Sense also provides the EvalTool, a data logging and analysis application for testing and troubleshooting your sensor during integration.

## How long can the IMX dead reckoning estimate position without GPS?

The IMX integrates IMU data to dead reckon (estimate position and velocity) between GPS updates and through brief GPS outages. This filters out GPS noise and provides cleaner, faster updates than GPS alone. The IMX is not designed for extended navigation without GPS aiding. When no position, velocity, or wheel/kinematic aiding is available for `DID_FLASH_CONFIG.deadReckoningTimeout` seconds (default 30 s; 0 disables the timeout), the INS switches from NAV to AHRS mode to constrain position and velocity drift. The position drift during dead reckoning depends on several factors, including system runtime, the motion experienced, and IMU bias stability.

## Can the IMX estimate position without GPS?

The IMX can estimate position for extended periods without GPS only in ground vehicle dead reckoning applications (see [Ground Vehicle Dead Reckoning](imx/dead-reckoning/dead_reckoning.md)). In standard mode (not ground vehicle dead reckoning), GPS is required for the initial position estimate and to aid IMU bias estimation. The IMX can dead reckon for brief periods without GPS. The quality of dead reckoning depends on the IMU bias estimates, which improve while GPS is aiding the INS.

## How does the IMX estimate roll/pitch during airborne coordinated turns (acceleration only in the Z axis and not in the X and Y axes)?

Acceleration alone would incorrectly indicate that the platform is level. GPS informs the IMX extended Kalman filter (EKF) of the motion the system experiences, so the EKF can distinguish acceleration due to motion from gravity. Without GPS (in AHRS mode), the EKF can only assume that the direction of gravity equals the average direction of acceleration measured over time. The IMX can still estimate roll and pitch during a coordinated turn because gyro integration prevents attitude drift over the short term, and level coordinated turns are cyclical, so the average gravity over an entire heading rotation can be observed. The AHRS solution has degraded attitude accuracy under sustained acceleration. The IMX solution is more accurate when aided by GPS.

## How does vibration affect navigation accuracy?

IMX accuracy may degrade under mechanical vibration exceeding 3 g of acceleration. Empirical data shows degradation at approximately 100-150 Hz. Vibration isolation in the mount may be necessary to reduce the vibration reaching the product and to improve accuracy.

## Can the IMX operate underwater?

The IMX can dead reckon only for short periods and in general requires GPS for position and velocity. The GPS antenna must be above the water surface for the GPS receiver to work. Ideally, the GPS antenna is fixed relative to the IMX (IMU) module, to maintain precision when moving faster than 2 m/s or accelerating faster than 0.8 m/s². However, the GPS antenna may be tethered above the IMX, floating on the water surface while the IMX is below it. The system position then reflects the GPS antenna position, and the attitude (roll, pitch, heading) reflects the IMX module orientation.

## Can the IMX operate at >4g acceleration?

Typical L1 GPS receivers lose fix above 4 g of acceleration because the Doppler variation becomes too large, and the receiver may become unstable or be unable to get or keep a fix. Acceleration also affects the stability of the GPS crystal oscillator.

On the IMX, the GPS receiver regains fix within seconds after acceleration drops below 4 g. The IMX tracks velocity and position using inertial navigation through a GPS outage for up to `DID_FLASH_CONFIG.deadReckoningTimeout` seconds (default 30 s), so it can track position through a launch shorter than that. Position and velocity drift grow with the length of the outage.

## Customer Support

For other questions, email us at [support@inertialsense.com](mailto:support@inertialsense.com).
