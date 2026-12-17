# Data Logging Example Project

This [ISLoggerExample](https://github.com/inertialsense/inertial-sense-sdk/tree/main/ExampleProjects/InertialSense_logger) project demonstrates data logging with Inertial Sense products (IMX) using the Inertial Sense SDK.

## Files

#### Project Files

* [ISLoggerExample.cpp](https://github.com/inertialsense/inertial-sense-sdk/blob/main/ExampleProjects/InertialSense_logger/ISLoggerExample.cpp)

#### SDK Files

* [SDK](https://github.com/inertialsense/inertial-sense-sdk/blob/main/src)


## Implementation

### Step 1: Add Includes

```c++
// Change these include paths to the correct paths for your project
#include "../../src/InertialSense.h"
```

### Step 2: Instantiate InertialSense class

```c++
	// InertialSense class wraps communications and logging in a convenient, easy to use class
	InertialSense inertialSense(dataCallback);
	if (!inertialSense.Open(argv[1]))
	{
		std::cout << "Failed to open com port at " << argv[1] << std::endl;
	}
```

### Step 3: Enable data logger

```c++
	// get log type from command line
	cISLogger::sSaveOptions options;
	options.logType = (argc < 3 ? cISLogger::LOGTYPE_DAT : cISLogger::ParseLogType(argv[2]));
	inertialSense.EnableLogger(true, "", options);
```

### Step 4: Enable data broadcasting

```c++
	// broadcast the standard set of post processing messages (ins, imu, etc.)
	inertialSense.BroadcastBinaryDataRmcPreset();

	// instead of the rmc preset (real-time message controller) you can request individual messages...
	// inertialSense.BroadcastBinaryData(DID_IMU, 6); // (startupNavDtMs default)
```

By default, data logs are stored in the `IS_logs` folder in the current directory.

```bash
build/IS_logs/LOG_SN30664_20180323_112822_0001.dat
```

## Compile & Run (Linux/Mac)

1. Create the build directory:
   ```bash
   cd InertialSenseSDK/ExampleProjects/InertialSense_logger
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
   ./ISLoggerExample /dev/ttyUSB0
   ```
## Compile & Run (Windows Powershell)
!!! note
    Install CMake for Windows natively, or install the CMake extension for Visual Studio.
1. Create the build directory:
   ```bash
   cd InertialSenseSDK/ExampleProjects/InertialSense_logger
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
   C:\InertialSenseSDK\ExampleProjects\InertialSense_logger\build\Release\ISLoggerExample.exe COM3
   ```

## Summary

This section covered the basic functionality needed to set up and communicate with Inertial Sense products. For further help, contact us through the [Inertial Sense SDK](https://github.com/inertialsense/InertialSenseSDK) GitHub repository.
