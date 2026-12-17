# Definitions

## GPS Time To Fix

The time the GPS receiver takes to get a fix (produce a navigation solution from the visible satellites) depends on the following startup conditions:

- **Cold start**: the receiver has no information from the last position (e.g., time, velocity, frequency) at startup. It must search the full time and frequency space and all possible satellite numbers. When a satellite signal is found, it is tracked to decode the ephemeris (18–36 seconds under strong signal conditions) while the other channels continue to search for satellites. Once enough satellites have valid ephemeris, the receiver can calculate position and velocity. Some GNSS receiver manufacturers call this startup mode Factory Startup.
- **Warm start**: the receiver has approximate time, position, and coarse satellite position data (almanac). After power-up, it normally needs to download ephemeris before it can calculate position and velocity. Ephemeris data is usually outdated after 4 hours, so the receiver typically performs a warm start if it has been powered down for more than 4 hours.
- **Hot start**: the receiver was powered down for a short time (4 hours or less), so its ephemeris is still valid. The receiver does not need to download ephemeris again, so this is the fastest startup.

Battery backup power supplied to the IMX preserves the GPS time, position, and coarse satellite positions (almanac) while the IMX is off. GPS almanac data is typically valid for several weeks.

## Preintegrated IMU

Also known as coning and sculling integrals, Δθ/Δv (delta theta, delta velocity), or integrated IMU. This manual uses the name "preintegrated IMU" or "PIMU". The integrals are computed at the IMU update rate (2, 4, or 8 kHz) and reset each time they are output. Preintegrated IMU data acts as a form of compression: it keeps the benefit of a high integration rate at a lower output data rate, and preserves the IMU data without adding filter delay. It is most effective for systems with higher dynamics and lower communication data rates. The IMX-5 uses the Bortz equation for angular rate, which yields the rotation from the previous pose, and full gyro and accelerometer integration for the change in body velocity from the previous pose. The PIMU is not integrated from each axis separately.

## IMU Bias Repeatability (Turn-on to Turn-on Bias)

The initial bias differs at each IMU power-up because of signal-processing initial conditions and physical properties. A more repeatable bias allows better tuning of INS parameters and faster bias estimation. A more variable turn-on bias makes INS convergence at startup slower.

## IMU Bias Stability (In-Run Bias)

The amount of bias change during one run after power-on. The change is caused by temperature, time, and mechanical stress. The INS navigation filter estimates the IMU biases to improve the state estimate. IMU bias stability directly affects the accuracy of the INS output.

## Random Walk

IMU sensors measure a signal plus noise, which is described as a stochastic process. When the INS integrates the IMU data, the sensor noise accumulates and produces a random walk, or drift, in the solution. Random walk directly affects the accuracy of the INS output.

## Sensor Orthogonality (Cross-Axis Alignment Error)

The three-axis gyro and accelerometer sensors in an IMU have measurement axes at 90 degrees to each other, which maximizes the observability of the system. In practice, manufacturing imperfections leave the sensing axes slightly misaligned from 90 degrees. This misalignment causes integration error in the INS and reduces accuracy. To correct cross-axis alignment error, the IMU is calibrated during manufacturing in a controlled motion environment.

<!-- COMMENTED OUT UNTIL IT GETS CONTENT

## Dynamic Accuracy

-->
