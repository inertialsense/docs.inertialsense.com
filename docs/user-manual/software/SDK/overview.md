# SDK

## Overview

The Inertial Sense open source software development kit (SDK) provides quick integration for communication with Inertial Sense products, including the IMX. It includes a data logger, math libraries, and a serial port interface for Linux and Windows.

## C vs. C++ Implementation

The Inertial Sense SDK provides both C and C++ implementations, compared below.

### C

- Easier implementation
- Lightweight
- Smaller code size
- Minimal subset of SDK files
- Recommended for smaller projects that require lower memory usage
- SDK files: `ISComm.c`

### C++

- Object-oriented device representation
- Integrated support for:
    - Communications: single or multiple data type callback functions
    - Serial port handling
    - Data logging
    - Firmware update (bootloader)
- Recommended for typical to advanced C++ applications and production-level integration
- SDK files: `InertialSense.cpp`

## Installing and Configuring Visual Studio

The SDK example projects can be compiled using gcc with CMake, or with Visual Studio. The following sections describe how to set up Visual Studio for the SDK example projects.

### Installing

The SDK example projects can be compiled using the free Community edition of Visual Studio. Install the Windows SDK in addition to Visual Studio, either as an option in the Visual Studio installer or with the separate Windows SDK installer.

- [Visual Studio](https://visualstudio.microsoft.com/downloads/)
- Windows SDK: install it as an option in the Visual Studio Installer, or with the [separate Windows SDK installer](https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk).

### Configuring

When compiling an Inertial Sense SDK example project in Visual Studio, select the installed Windows SDK version in the project properties:

`Project properties > General > Windows SDK Version > [Currently Installed Version]`

![Visual Studio Windows SDK version setting](../../images/VisualStudioWindowsSDK.png)

## SDK Example Projects Overview

| Example Project                                         | Language | Description                                                  |
| ------------------------------------------------------- | -------- | ------------------------------------------------------------ |
| [NMEA Communications](../SDK/CommunicationsAscii.md)   | C        | How to use the SDK for NMEA communication.                   |
| [Binary Communications](../SDK/CommunicationsBinary.md) | C        | How to use the SDK for binary communication.                 |
| [Firmware Update](../SDK/FirmwareUpdate.md)             | C        | How to use the bootloader for embedded firmware update.      |
| [Data Logger](../SDK/DataLogger.md)                     | C++      | How to use SDK data logging.                                 |
| [CLTool](../SDK/InertialSenseClassCLTool.md)            | C++      | Open source project showing how to use the InertialSense C++ class. It combines all SDK capabilities, including serial communication, data logging to file, and embedded firmware update. |

## 
