# GPX System Status

The current definitions of the GPX system status are in `data_sets.h` in the Inertial Sense SDK. The status is output in `DID_GPX_STATUS` as a `gpx_status_t` structure.

## Status

The `status` field of `gpx_status_t` holds the system status. See `eGpxStatus` for the flag definitions.

## Hardware Status

The `hdwStatus` field of `gpx_status_t` holds the hardware status. See `eGPXHdwStatusFlags` for the flag definitions.
