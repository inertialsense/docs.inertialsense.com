# NTRIP

Networked Transport of RTCM via Internet Protocol (NTRIP) is an open standard protocol for streaming differential data over the internet, following specifications published by RTCM. An NTRIP system has three major parts: the NTRIP server, the NTRIP caster, and the NTRIP client.

1. The NTRIP server is a PC or onboard computer running NTRIP server software that communicates directly with a GNSS reference station.
2. The NTRIP caster is an HTTP server that receives streaming RTCM data from one or more NTRIP servers and streams it to one or more NTRIP clients over the internet.
3. The NTRIP client receives streaming RTCM data from the NTRIP caster and applies it as real-time corrections to a GNSS receiver.

![NTRIP system](./images/ntrip.png)

The EvalTool and CLTool provide NTRIP client functionality for use with the IMX RTK rover. Typically, the NTRIP client connects over the internet to an NTRIP service provider and passes the RTCM 3.3 corrections to the IMX and ZED-F9P rover connected over USB or serial. The EvalTool and CLTool NTRIP client also supports virtual reference stations (VRS).

!!! important
    When using a **virtual reference station** (**VRS**), the rover must output the **NMEA GGA** message, which is returned to the NTRIP caster. Without it, the NTRIP caster does not provide corrections.

## NTRIP RTCM3 Messages

The NTRIP server must provide the necessary subset of the [RTCM3 messages](../imx/gnss-aiding/imx_gnss_ublox.md#zed-rover-messages) supported by the IMX RTK rover. The following example lists compatible RTCM3 base output messages from a Trimble NTRIP RTK base station.

### Required RTCM Messages for RTK Positioning

| Message Type | Description                           |
| ---- | ------------------------------------- |
| RTCM 1005 | Stationary RTK reference station ARP  |
| RTCM 1074, 1075, or 1077 | GPS MSM4, MSM5, or MSM7        |
| RTCM 1084, 1085, or 1087 | GLONASS MSM4, MSM5, or MSM7     |
| RTCM 1094, 1095, or 1097 | Galileo MSM4, MSM5, or MSM7          |
| RTCM 1230 | GLONASS code-phase biases             |
