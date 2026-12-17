# C++ API - Inertial Sense Class and CLTool Example Project

The [InertialSense C++ class](https://github.com/inertialsense/inertial-sense-sdk/blob/main/src/InertialSense.cpp), defined in `InertialSense.h/.cpp`, provides all SDK capabilities, including serial communication, data logging to file, and embedded firmware update for Inertial Sense products.

## CLTool Example

The [Command Line Tool (CLTool)](https://github.com/inertialsense/inertial-sense-sdk/tree/main/cltool) is an open source project that shows how to use the InertialSense C++ class. The CLTool can be compiled on most operating systems using CMake and gcc, and is used to communicate with, log data from, and update firmware on Inertial Sense products. A Visual Studio project for Windows is also included.  See [Using CLTool](../cltool.md) for details on compiling and running the CLTool.

### Implementation Keywords

The following keywords in the CLTool source code identify the steps of the InertialSense class implementation.

```c++
/* SDK Implementation Keywords:
 * [C++ COMM INSTRUCTION] - C++ binding API, InertialSense class with binary
 * communication protocol and serial port support for Linux and Windows.
 * [LOGGER INSTRUCTION] - Data logger.
 * [BOOTLOADER INSTRUCTION] - Firmware update feature.
 */
```

## Serial Communications

### Step 1: Instantiate InertialSense class

Include the InertialSense header file. Create an InertialSense object, passing in the port factories (empty here, to use the defaults) and the device factories.

```c++
#include "InertialSense.h"

// [C++ COMM INSTRUCTION] 1.) Create InertialSense object, passing in the port and device factories to use.
InertialSense inertialSenseInterface({}, {&CltoolDeviceFactory::getInstance()});
```

### Step 2: Open serial port

Open the serial port by specifying the COM port, the baud rate, and whether to disable broadcasts when the port closes.

```c++
if (!inertialSenseInterface.Open(g_commandLineOptions.comPort.c_str(),
   g_commandLineOptions.baudRate,
   g_commandLineOptions.disableBroadcastsOnClose))
{
	cout << "Failed to open serial port at " << g_commandLineOptions.comPort.c_str() << endl;
	return -1; // Failed to open serial port
}
```

### Step 3: Enable data broadcasting

The following enables data broadcasting from the IMX at a specified period in milliseconds.

``` C++
cltool_setupCommunications(inertialSenseInterface)
```

### Step 4: Read data

Call the `Update()` method at regular intervals to send and receive data.

``` C++
// Main loop. Could be in separate thread if desired.
while (!g_inertialSenseDisplay.ControlCWasPressed())
{
	if (!inertialSenseInterface.Update())
	{
		// device disconnected, exit
		break;
	}
}
```

### Step 5: Handle received data

New data is delivered through a virtual method of the `ISDevice`-derived device class (`CltoolDevice`) that the CLTool registers with its device factory.

``` C++
int CltoolDevice::onIsbDataHandler(p_data_t *data, port_handle_t port)
{
	// Print data to terminal
	g_inertialSenseDisplay.ProcessData(data);

	// uDatasets is a union of all datasets that we can receive. See data_sets.h for a full list of all available datasets.
	uDatasets d = {};
	copyDataPToStructP(&d, data, sizeof(uDatasets));

	// Example of how to access dataset fields.
	switch (data->hdr.id)
	{
	case DID_INS_2:
		d.ins2.qn2b; // quaternion attitude
		d.ins2.uvw; // body velocities
		d.ins2.lla; // latitude, longitude, altitude
		break;
	case DID_INS_1:
		d.ins1.theta; // euler attitude
		d.ins1.lla; // latitude, longitude, altitude
	break;
	case DID_IMU: d.dualImu; break;
	case DID_PIMU: d.dThetaVel; break;
	case DID_GNSS1_POS: d.gpsPos; break;
	case DID_MAGNETOMETER: d.mag; break;
	case DID_BAROMETER: d.baro; break;
	case DID_SYS_SENSORS: d.sysSensors; break;
	}

	return 0;
}
```

### Step 6: Close interface

Close the interface when your application finishes.

```C
// Close cleanly to ensure serial port and logging are shutdown properly. (optional)
inertialSenseInterface.Close();
```

## Data Logging

### Step 1: Configure and Start Logging

```C
// [LOGGER INSTRUCTION] Setup and start data logger
if (!cltool_setupLogger(inertialSenseInterface))
{
	cout << "Failed to setup logger!" << endl;
	return -1;
}
```

## Compile & Run (Linux/Mac)
1. Create the build directory:
   ```bash
   cd cltool
   mkdir build
   ```
2. Run CMake from the build directory:
   ```bash
   cd build
   cmake ..
   ```
3. Compile using make:
   ```bash
   make
   ```
4. If necessary, add the current user to the `dialout` and `plugdev` groups to read and write the USB serial ports, then reboot the computer:
   ```bash
   sudo usermod -a -G dialout $USER
   sudo usermod -a -G plugdev $USER
   ```
5. Run the executable:
   ```bash
   ./cltool
   ```

## Compile & Run (Windows Powershell)
!!! note
    Install CMake for Windows natively, or install the CMake extension for Visual Studio.
1. Create the build directory:
   ```bash
   cd InertialSenseSDK/cltool
   mkdir build
   ```
2. Run CMake from the build directory:
   ```bash
   cd build
   cmake ..
   ```
3. Compile:
   ```bash
   cmake --build .
   ```

4. Run the executable:
   ```bash
   C:\InertialSenseSDK\cltool\build\Release\cltool.exe
   ```


## Summary

This section covered the basic functionality needed to set up and communicate with Inertial Sense products. For further help, contact us through the [Inertial Sense SDK](https://github.com/inertialsense/InertialSenseSDK) GitHub repository.
