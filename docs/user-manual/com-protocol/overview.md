# Protocol Overview

The Inertial Sense products support the binary and NMEA protocols for communication.

## Binary vs. NMEA

The following table compares the binary and NMEA protocols.

<!-- THIS TABLE IS DUPLICATED IN THE BINARY AND NMEA PROTOCOL SECTIONS -->

|                       | **NMEA Protocol**                        | **Binary Protocol**                             |
| --------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Data Efficient**    | No. Numbers are ASCII text and must be converted to floating point and integer values for use by an application. Data occupies more memory. | Yes. Numbers are in the native binary floating point and integer formats. Data occupies less memory. |
| **Human Readable**    | Yes                                                          | No                                                           |
| **Complexity**        | Packets are easier to parse.                                  | Packet encoding, decoding, and parsing are more complex. Using the SDK is recommended. |
| **SDK Support**       | Yes (limited)                                                | Yes (extensive)                                                 |
| **Data Access**       | Limited to sensor and INS output.                            | Comprehensive access to all data and configuration settings. |
| **Recommended Use**   | Rapid prototyping, simple projects, and devices that support NMEA. | Moderate to advanced applications.                           |
| **Apps and Examples** | [NMEA Communications Example](../software/SDK/CommunicationsAscii.md) | EvalTool, CLTool, [Binary Communications Example](../software/SDK/CommunicationsBinary.md), [Firmware Update Example](../software/SDK/FirmwareUpdate.md), [Data Logger Example](../software/SDK/DataLogger.md) |
