# Coordinate Frames

In this manual, coordinate frame systems are referred to as frames. This page helps developers choose and implement the appropriate coordinate frames for their application. The following frames are relative to the IMX itself.

## Coordinate Frame Relationship

The relationship between the Hardware Frame, Sensor Frame, and INS Output Frame is as follows.

![Coordinate frame relationship](../images/coordinate_frame_relationship.svg)

!!! note
    The ***Hardware Frame*** and ***Sensor Frame*** are equivalent when the sensor rotation in `DID_FLASH_CONFIG.sensorConfig` is zero. The ***Sensor Frame*** and ***INS Output Frame*** are equivalent when `DID_FLASH_CONFIG.insRotation` and `DID_FLASH_CONFIG.insOffset` are zero.

## Hardware Frame

The Hardware Frame is labeled "X" and "Y" on the hardware, indicating the direction of the sensing elements in the IMX.

![IMX hardware frame](../images/IMX_5.0_800w_hw_frame.jpg)

![Rugged-3 hardware frame](../images/RUG-3.0-G2_hw_frame.png)

The IMX follows the right-hand rule for XYZ axis direction and angular rotation.

![Coordinate frames](../images/coordinate_frames.png)

## Sensor Frame

The IMU and magnetometer data (`DID_IMU` and `DID_MAGNETOMETER`) are in the Sensor Frame. The ***Hardware Frame*** is rotated into the ***Sensor Frame*** in multiples of 90° using the `SENSOR_CFG_SENSOR_ROTATION_MASK` bits of `DID_FLASH_CONFIG.sensorConfig`, as defined in `enum eSensorConfig`.

## INS Output Frame

The INS output data (`DID_INS_1`, `DID_INS_2`, `DID_INS_3`) is in the INS Output Frame. The translation from the Sensor Frame to the INS Output Frame is:

1. Sensor Frame → Intermediate Output Frame: rotation by the `DID_FLASH_CONFIG.insRotation` Euler angles (in the order heading, pitch, roll), in radians.
2. Intermediate Output Frame → INS Output Frame: offset by `DID_FLASH_CONFIG.insOffset`, in meters.

If `DID_FLASH_CONFIG.insRotation` and `DID_FLASH_CONFIG.insOffset` are zero, the Sensor Frame and the INS Output Frame are the same.

## North-East-Down (NED) Frame

Position estimates can be output in the North-East-Down (NED) frame, defined as follows:

* Right-handed, Cartesian, non-inertial, geodetic frame with its origin on the surface of the Earth (WGS84 ellipsoid).
* Positive X axis points north, tangent to the WGS84 ellipsoid.
* Positive Y axis points east, tangent to the WGS84 ellipsoid.
* Positive Z axis points down into the ground, completing the right-handed system.

## Earth-Centered Earth-Fixed (ECEF) Frame

The Earth-Centered Earth-Fixed (ECEF) frame is defined as follows:

* Right-handed, Cartesian, non-inertial frame with its origin at the center of the Earth.
* Fixed to and rotates with the Earth.
* Positive X axis aligns with the WGS84 X axis, which aligns with the International Earth Rotation and Reference Systems Service (IERS) Prime Meridian.
* Positive Z axis aligns with the WGS84 Z axis, which aligns with the IERS Reference Pole (IRP) that points toward the North Pole.
* Positive Y axis aligns with the WGS84 Y axis, completing the right-handed system.

![ECEF coordinate frame](../images/ecef_frame.png)

## Coordinate Frame Transformation Functions

The following examples show how to rotate between frames using utility functions defined in the [Inertial Sense SDK](https://github.com/inertialsense/InertialSenseSDK).

### Body Frame to NED Frame

The following example converts body velocity `DID_INS_2.uvw` to NED velocity `vel_ned`.

```c++
#include "SDK/src/ISPose.h"
quatRot( vel_ned, DID_INS_2.qn2b, DID_INS_2.uvw );
```

The following example computes the ground track heading in the local tangent plane from the `DID_INS_2.uvw` body velocity.

```c++
#include "SDK/src/ISPose.h"
quatRot( vel_ned, DID_INS_2.qn2b, DID_INS_2.uvw );
ground_track_heading = atan2f( vel_ned[1], vel_ned[0] );
```

The following example removes gravity from the IMU-measured acceleration.

```c++
#include "SDK/src/ISPose.h"
Vector gravityNED = { 0, 0, -9.80665 };    // m/s^2
Vector gravityBody;
Vector accMinusGravity;
// Rotate gravity into body frame
quatConjRot( gravityBody, DID_INS_2.qn2b, gravityNED );
// Subtract gravity from IMU acceleration output
sub_Vec3_Vec3( accMinusGravity, DID_IMU.I[0].acc, gravityBody );
```

### ECEF Frame to NED Frame

This example converts ECEF velocity `vel_ecef` to NED velocity `vel_ned`.

```c++
#include "SDK/src/ISPose.h"
quat_ecef2ned( lla[0], lla[1], qe2n );
quatConj( qn2e, qe2n );
quatRot( vel_ned, qn2e, vel_ecef );
```

