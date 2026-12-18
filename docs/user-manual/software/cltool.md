# CLTool

## Overview

The Inertial Sense CLTool is a command-line utility that reads and displays data, updates firmware, and logs data from Inertial Sense products. The CLTool is also example source code that shows how to integrate the Inertial Sense SDK into your own software. It can be compiled for Linux, macOS, Windows, and embedded platforms.

## Help Menu

```bash
# Command line utility for communicating, logging, and updating firmware with Inertial Sense product line.

EXAMPLES
    cltool -c /dev/ttyS2 -did DID_INS_1 DID_GNSS1_POS DID_PIMU      # stream DID messages
    cltool -c /dev/ttyS2 -did 4 13 3                # stream same as line above
    cltool -c /dev/ttyS2 -did 4=5                   # stream DID_INS_1 at startupNavDtMs x 5
    cltool -c /dev/ttyS2 -presetPPD                 # stream post processing data (PPD) with INS2
    cltool -c /dev/ttyS2 -presetPPD -lon -lts=1     # stream PPD + INS2 data, logging, dir timestamp
    cltool -c /dev/ttyS2 -edit DID_FLASH_CONFIG     # edit DID_FLASH_CONFIG message
    cltool -c /dev/ttyS2 -baud=115200 -did 5 13=10  # stream at 115200 bps, GNSS streamed at 10x startupGnssDtMs
    cltool -c * -baud=921600                        # 921600 bps baudrate on all serial ports
    cltool -c COM2,COM4,COM5 -did DID_INS_1              # connect to multiple ports (comma-separated)
    cltool -c spi:///dev/spi0.0 -did DID_INS_1               # SPI device, mode 3 default
    cltool -c spi:///dev/spi0.0[b2000000,d18] -did DID_INS_1  # SPI: 2 MHz, data-ready on GPIO 18
    cltool -c /dev/spi0.0[b2000000,d18] -did DID_INS_1        # SPI: bare device path with opts
    cltool -rp logs/20170117_222549                 # replay log files from a folder
    cltool -rp logs/20170117_222549 -get 12         # show first DID_FLASH_CONFIG value from a log
    cltool -rp logs/20170117_222549 -list-dids      # list all DIDs found in log files
    cltool -c /dev/ttyS2 -rover=ntrip://user:password@192.168.1.100:7777/mount        # Connect to RTK NTRIP base
    cltool -c /dev/ttyS2 -get 1,4,13,DID_GNSS1_POS                                    # Return specific DIDs
    cltool -c /dev/ttyS2 -get "{DID_INS_1: {insStatus, theta}, DID_INS_2: {qn2b}}"    # Return portion of two DIDs
    cltool -c /dev/ttyS2 -set "{DID_FLASH_CONFIG: {gnss1AntOffset[1]: 0.8}}"          # Set one value in DID array
    cltool -c /dev/ttyS2 -set "{DID_FLASH_CONFIG: {gnss1AntOffset: [0.8, 0.0, 1.2]}}" # Set values in DID
    cltool -c /dev/ttyS2 -nmea=ASCE,0,GxGGA,1                                         # Send NMEA message, display rx NMEA
    cltool -c tcp://192.168.1.100:7777 -nmea=ASCE                                     # Send NMEA query over TCP
    cltool -c COM2,COM4 -nmea                                                         # Listen for NMEA on two ports
    cltool -c /dev/ttyS2 -cbor-get "{CONFIG_INS: {dynamicModel, rotation}}"           # Read fields over CBOR
    cltool -c /dev/ttyS2 -cbor-set "{CONFIG_INS: {rotation[1]: 0.8}}"                 # Set one value over CBOR

EXAMPLES (Firmware Update)
    cltool -c /dev/ttyS2 -ufpkg fw/IS-firmware.fpkg
    cltool -c /dev/ttyS2 -uf fw/IS_IMX-5.hex -ub fw/IS_bootloader-STM32L4.hex -uv

OPTIONS (General)
    -baud=BAUDRATE  Set serial port baudrate.  Options: 115200, 230400, 460800, 921600 (default)
    -c DEVICE_PORT  Select port(s): serial port (e.g., /dev/ttyUSB0 or COM5), tcp://IP:port, or a comma-separated list of these.
                    Set DEVICE_PORT to "*" for all ports or "*4" for only first four.
    -c spi:///DEVICE_PATH[OPTS]  Select SPI device (e.g., spi:///dev/spi0.0). Optional comma-separated OPTS in brackets:
           b<HZ>     SPI clock speed in Hz (default: 1000000 Hz = 1 MHz).
           d<GPIO>   GPIO number for data-ready input (omit to disable).
           m<MODE>   SPI clock/phase mode 0-3 (default: 3).
    -sn DEVICE_ID   Discover all devices and connect to the one matching the given identifier. Accepts: 129495, SN129495, or IMX-5.0:SN129495. Alternative to -c.
    -device TYPE    Discover all devices and open only those matching TYPE. Options: imx, imx5, imx6, gpx. Implies -c * if no -c port is given.
    -dboc           Send stop-broadcast command `$STPC` on close.
    -dur=SECONDS    Run for SECONDS (decimals allowed), then exit.
    -h --help       Display this help menu.
    -list-devices   Discovers and prints a list of discovered Inertial Sense devices and connected ports.
    -use-mdns       Enable mDNS network discovery of remote devices (e.g., socat TCP-forwarded serial ports).
    -use-relay      Enable HTTP relay discovery (bridgeboard / SSE); auto-enable all mDNS-discovered relay hosts.
    -use-relay=URL[,URL...]  Register and enable one or more manual relay host URLs (any of "http://host:port", "host:port", or bare hostname/IP).
    -use-relay-only=HOST[,HOST...]  When auto-enabling mDNS-discovered relays, enable only hosts whose hostname matches the whitelist.
    -use-relay-list Enable relay discovery, print the resulting host list, and exit.
                    Relay connections are annotated with name 'cltool', this command line as the purpose, and priority
                    high during a firmware update (normal otherwise). Override with the environment variables
                    IS_RELAY_CLIENT_NAME, IS_RELAY_CLIENT_PURPOSE, IS_RELAY_CLIENT_PRIORITY and IS_RELAY_CLIENT_LINK.
    -lm             Listen mode for ISB. Does not send the stop-broadcast command on start, so the device's current output
                    is left unchanged. Disables device validation (-vd). Requests such as -did and -edit are still sent.
    -magRecal[n]    Recalibrate magnetometers (n is sent as DID_MAG_CAL.state): 1=multi-axis (holds until the sphere fit reaches 70%), 2=single-axis, 3=multi-axis extended (holds until the sphere fit reaches 85%), 4=multi-axis manual (holds until released with 102), 5=multi-axis classic (the documented procedure: no sphere-fit hold)
    -nmea=[s]       Send stop-broadcast command `$STPC`, then NMEA message s with added checksum footer. Display rx NMEA. (`-nmea=ASCE,0,GxGGA,1`) With s empty (`-nmea=`), only sends `$STPC`.
    -nmea           Listen mode for NMEA. Displays rx NMEA and sends nothing to the device.
                    Only rx NMEA with a valid checksum is displayed, timestamped. Works with any -c port type. Runs until 'q' or -dur.
    -q              Quiet mode, no display.
    -raw-out        Outputs all data in a human-readable raw format (used for debugging/learning the ISB protocol).
    -reset          Issue software reset.
    -s              Scroll displayed messages to show history.
    -stats          Display statistics of data received.
    -survey=[s],[d] Survey-in and store base position to refLla: s=[2=3D, 3=float, 4=fix], d=durationSec
    -sysCmd=[c]     Send DID_SYS_CMD c (see eSystemCommand) command then exit the program.
    -vd             Disable device validation.  Use to keep port(s) open even if device response is not received.
                    Still sends the stop-broadcast command on start (use -lm to skip it).
    -verbose[=n]    Enable verbose event logging to inertial_sense.log. Use optional '=n' to specify log level between 0 (errors only) and 99 (all events)
    -v              Print version information.

OPTIONS (Special)
    -cal-upload FILE_PATH     Upload calibration data from FILE_PATH file to the IMX.
    -factoryReset   Reset IMX flash config to factory defaults.
    -romBootloader  Reboot into ROM bootloader mode.  Requires power cycle and reloading bootloader and firmware.

OPTIONS (Event)
    -evf=[t],[po],[pr],[id]    Sets which DID_EVENT's can be broadcast for debug purposes.
         target:        t=[0=device, 1=device's GNSS1 port, 2=device's GNSS2 port],
         portMask:      po=[0x80=currentPort, 0x08=USB port, 0x04=UART2, 0x02=UART1, 0x01=UART)],
         priorityLevel: pr=[Priority ID's to be enabled. See:eEventPriority for protocol EV_ID values].
             It is recommended to have a minimum level of 1 at all times to allow broadcast of critical errors.
         msgTypeIdMask: id=[Protocol ID's to be enabled. Mask together protocol EV_ID value (0x01 << EV_ID).
             See:eEventProtocol for protocol EV_ID values]. It is recommended to mask (0x01 << EVENT_MSG_TYPE_ID_ASCII)
             at all times to allow broadcast of critical errors.

OPTIONS (Firmware Update)
    -ufpkg FILEPATH Update firmware using firmware package file (.fpkg) at FILEPATH.
    -uf FILEPATH    Update app firmware using .hex file FILEPATH.  Add -baud=115200 for systems w/ baud limits.
    -ub FILEPATH    Update bootloader using FILEPATH (.hex for IMX-5, .bin for uINS-3/EVB-2) if version is old. Must be used with option -uf.
    -fb             Force bootloader update regardless of the version.
    -uv             Show verification progress for uINS-3/EVB-2 bootloader updates. Application firmware is not verified.
    -fw-set-policy POLICY[:PATTERN]  Set update policy (skip, if-newer, force).
                                       Without :PATTERN, sets default for all targets.
                                       With :PATTERN, overrides policy for matching
                                       step labels or target names (case-insensitive
                                       substring match). Can be specified multiple times.

OPTIONS (Messages)
    -get <DID1>,<DID2>,...                   Return values of dataset(s). DID may be a name or number.
    -get "{<DID>: {<FIELD1>,<FIELD2>,...}}"  Return values of dataset(s). DID may be a name or number. YAML input format.
                                             Examples: -get 1,4,12,DID_GNSS1_POS
                                                       -get "{DID_INS_1,DID_GNSS1_POS}"
                                                       -get "{DID_INS_1: {insStatus, theta}, DID_INS_2: {qn2b}}"
    -set "{<DID>: {<FIELD1>: <VALUE>, ...}}" Set values of dataset(s). DID may be a number or name. YAML input format.
                                             Examples: -set "{DID_FLASH_CONFIG: {gnss1AntOffset: [0.8, 0.0, 1.2]}}"
                                                       -set "{DID_FLASH_CONFIG: {gnss1AntOffset[2]: 1.2}}"
                                                       -set "{12: {ioConfig: 0x1a2b012c, ser2BaudRate: 921600}}"
    -cbor-get "{<DOMAIN>: {<FIELD1>,<FIELD2>,...}}" As -get, over CBOR (DID_CBOR). Root keys are domains: registry name (CONFIG_SYSTEM) or number.
                                             Examples: -cbor-get CONFIG_SYSTEM
                                                       -cbor-get "{CONFIG_PORTS: {Port}}" -cbor-dst=GPX
    -cbor-set "{<DOMAIN>: {<FIELD1>: <VALUE>, ...}}" As -set, over CBOR. Numeric keys (incl. MSG_* keys) are sent as given.
                                             Examples: -cbor-set "{CONFIG_INS: {rotation[2]: 1.2}}"
                                                       -cbor-set "{RMC_STORED: [{SUB_PORTS: [USB], RMC_PRESET: INS}]}"
    -cbor-dst=<FILTER>    Device(s) a -cbor-get/-cbor-set addresses: TYPE[-MAJOR[.MINOR]][::SN], parts left out match any
                          (GPX, GPX-1.0, IMX-5.0::SN62797), or all.
                          Without it, the device at the other end of the link answers. A wildcard collects every reply.
    -cbor-ack=<LEVEL>     Reply level of a -cbor-set: none, minimal (default: errors and adjusted values) or detailed.
    -cbor-timeout=<MS>    Time allowed for each CBOR reply (default 1000).
    -cbor-out[=raw]       Print every DID_CBOR message sent and received, in CBOR diagnostic notation with
                          registry names (=raw: plain diagnostic notation).
    -did [DID#<=PERIODMULT> DID#<=PERIODMULT> ...]  Stream 1 or more datasets and display w/ compact view.
    -edit [DID#<=PERIODMULT>]                       Stream and edit 1 dataset.
          Each DID# can be the DID number or name and appended with <=PERIODMULT> to decrease message frequency.
          Message period = source period x PERIODMULT. PERIODMULT is 1 if not specified.
          DID_PIMU ignores PERIODMULT and always streams at the nav update period.
          Common DIDs: DID_INS_1, DID_INS_2, DID_INS_4, DID_PIMU, DID_IMU, DID_GNSS1_POS,
          DID_GNSS2_RTK_CMP_REL, DID_BAROMETER, DID_MAGNETOMETER, DID_FLASH_CONFIG (see data_sets.h for complete list)
    -dids           Print list of all DID datasets
    -persistent     Save current streams as persistent messages enabled on startup
    -presetPPD      Send RMC preset to enable IMX post processing data (PPD) stream with ground vehicle
                    data (same as -preset=PPD_GROUND_VEHICLE)
    -presetINS      Send RMC preset to enable INS data stream
    -presetGNSS     Send RMC preset to enable GNSS data stream
    -presetGPXPPD   Send RMC preset to enable GPX post processing data (PPD) stream
    -preset=<NAME>  Send the named RMC preset: INS, PPD (IMX PPD without ground vehicle data),
                    PPD_GROUND_VEHICLE, PPD_RTK (PPD + RTK debug) or PPD_GPX

OPTIONS (Writing to data log file)
    -lon            Enable logging
    -lt=TYPE        Log type: raw (default), dat, csv, kml or json
    -lp PATH        Log data to path (default: ./IS_logs)
    -lmb=MB         File culling: Log drive usage limit in MB. (default: 0). `-lmb=0 -lms=0` disables file culling.
    -lms=PERCENT    File culling: Log drive space limit in percent of total drive, 0.0 to 1.0. (default: 0.5)
    -lmf=BYTES      Log max file size in bytes (default: 5242880)
    -lts=FOLDER     Log sub folder: 1 for timestamp (default), 0 or blank for none, else use FOLDER as is

OPTIONS (Reading from data log file)
    -r              Replay data log from default path
    -rp PATH        Replay data log from PATH
    -rs=SPEED       Replay data log at x SPEED. SPEED=0 runs as fast as possible.
    -list-dids      List all DID messages found in replay data log with occurrence counts (use with -rp)
                         Example: -rp logs/20170117_222549 -list-dids

OPTIONS (READ flash config) - DEPRECATED, use `-get` instead
    -imxFlashCfg                                # List all "keys" and "values" in IMX
    -gpxFlashCfg                                # List all "keys" and "values" in GPX
    "-imxFlashCfg=[key]|[key]|[key]"            # List specific IMX values
    "-gpxFlashCfg=[key]|[key]|[key]"            # List specific GPX values

OPTIONS (WRITE flash config) - DEPRECATED, use `-set` instead
    "-imxFlashCfg=[key]=[value]|[key]=[value]"  # Set key / value pairs in IMX flash config.
    "-gpxFlashCfg=[key]=[value]|[key]=[value]"  # Set key / value pairs in GPX flash config.
                                                # Surround with "quotes" when using pipe operator.
EXAMPLES
    cltool -c /dev/ttyS2 -imxFlashCfg  # Read from device and print all keys and values
    cltool -c /dev/ttyS2 "-imxFlashCfg=insOffset[1]=1.2|ser2BaudRate=115200"  # Set multiple values

OPTIONS (RTK Rover / Base)
    -rover=URL
        As a rover (client), receive RTK corrections.  Examples:
            -rover=ntrip://username:password@192.168.1.100:7777/mountpoint   (NTRIP, username:password@ optional)
            -rover=tcp://192.168.1.100:7777                                  (raw RTCM3 over TCP)
            -rover=/dev/ttyS2                   (serial port, baud rate from -baud=, which also sets the -c port baud rate)
    -base=tcp://[IP]:[port]   As a Base (server), send RTK corrections.  Examples:
            -base=tcp://:7777                           (IP is optional)
            -base=tcp://192.168.1.43:7777
```

## Compile & Run (Linux/Mac)

1. Install CMake. On macOS, download CMake from <https://cmake.org/download/> and install the command-line tools:
    ```bash
    sudo "/Applications/CMake.app/Contents/bin/cmake-gui" --install
    ```
    On Linux:
    ```bash
    sudo apt-get install cmake
    ```
2. Create the build directory:
   ```bash
   cd cltool
   mkdir build
   ```

3. Run CMake from the build directory:
   ```bash
   cd build
   cmake ..
   ```

4. Compile using make:
   ```bash
   make
   ```

5. If necessary, add the current user to the `dialout` and `plugdev` groups to read and write the USB serial ports, then reboot the computer:
   ```bash
   sudo usermod -a -G dialout $USER
   sudo usermod -a -G plugdev $USER
   ```

6. Run the executable from the build directory:
   ```bash
   ./cltool
   ```

## Compile & Run (Windows CMake CL)

1. Install CMake for Windows.

2. Create the build directory:
    ```bash
    cd cltool
    mkdir build
    ```

3. Run CMake from the build directory:
   ```bash
   cd build
   cmake ..
   ```

4. Compile:
   ```bash
   cmake --build .
   ```

5. Run the executable from the `Release` (or `Debug`) folder, depending on the CMake configuration:
   ```bash
   cd Release
   cltool.exe
   ```

## Compile & Run (Windows CMake Visual Studio)

Visual Studio supports CMake projects. Follow Microsoft's instructions: <https://learn.microsoft.com/en-us/cpp/build/cmake-projects-in-visual-studio>

## Updating Firmware with CLTool

### Updating Using a Firmware Package

A firmware package file updates multiple devices in one process, including an IMX-GPX module pair. The CLTool needs only the path of the firmware package file and the serial port of the device to update. The file extension of a firmware package is `.fpkg`.

!!! note
    Updating IMX-5 firmware using a firmware package is not yet supported.

```bash
cltool -c DEVICE_PORT -ufpkg FILEPATH
```

For example:

```bash
cltool -c /dev/ttyACM0 -ufpkg IS-firmware_2.0.3_2024-03-18_213925.fpkg
```

#### Update policy

By default, a firmware package only installs an image that is newer than the firmware already running on the device (the `if-newer` policy).  An image that is older than, or the same version as, the one on the device is skipped.  A skipped image is not an error: the update completes successfully and the device is left unchanged.  The log shows why, for example `Ignoring Update. New firmware fw3.2.0-snap.88 is older than device fw3.2.1-snap.95.`

Use `-fw-set-policy` to change this:

| Policy | Behavior |
| ------ | -------- |
| `if-newer` | (Default) Install an image only if its version is newer than the device's current version. |
| `force` | Install the image regardless of the version on the device.  Use this to reinstall the same firmware or to downgrade. |
| `skip` | Do not install the image. |

Without `:PATTERN`, the policy applies to every target in the package.  With `:PATTERN`, it applies only to the update steps or targets whose name contains the pattern (case-insensitive), and the option can be repeated.

```bash
# Reinstall or downgrade every target in the package
cltool -c /dev/ttyACM0 -ufpkg IS-firmware.fpkg -fw-set-policy force

# Force only the IMX target and leave the other targets on the default policy
cltool -c /dev/ttyACM0 -ufpkg IS-firmware.fpkg -fw-set-policy force:imx
```

After an image is installed, the updater waits for the device to restart and checks that it reports the version that was installed.  If the device reports a different version, or does not respond, the update fails with the message `Update failed: ... reports firmware ..., but firmware ... was uploaded.` and cltool exits with an error.

### Updating Using a Single Firmware File (Legacy Mode)

The following options update device firmware using the legacy method, which works only with the IMX-5 and earlier products (IMX-3, EVB-2, etc.).

```bash
cltool -c DEVICE_PORT -uf [FW_FILEPATH] -ub [BL_FILEPATH] -uv
```

| Options             | Description                                                  |
| ------------------- | ------------------------------------------------------------ |
| `-c DEVICE_PORT`    | Specifies the device serial or USB port (e.g., `/dev/ttyACM0`). |
| `-uf [FW_FILEPATH]` | Specifies the application firmware file path.                |
| `-ub [BL_FILEPATH]` | (Optional) Specifies the bootloader firmware file. The bootloader is updated only if the file version is newer than the bootloader on the device. |
| `-uv`               | (Optional) Show verification progress for uINS-3/EVB-2 bootloader updates. Application firmware is not verified. |

For example:

```bash
cltool -c /dev/ttyS2 -uf fw/IS_IMX-5.hex -ub fw/IS_bootloader-STM32L4.hex -uv
```

!!! note
    The firmware can only be updated at the following baud rates: 3000000, 921600, 460800, 230400, 115200.

## CBOR Messaging

On firmware that supports CBOR messaging (`DID_CBOR`), `-cbor-get` and `-cbor-set` read and write configuration in the same YAML form as `-get` and `-set`. The root keys are domains, such as `CONFIG_SYSTEM`, `CONFIG_INS`, `CONFIG_GNSS` or `RMC_STORED`, by name or number; a binary DID's settings are found in the domains they belong to. Fields use the CBOR registry names. Replies are printed as YAML.

The domains and fields available are listed in [CBOR Parameters](../com-protocol/cbor-parameters.md), and the messages themselves are described in [CBOR Messaging](../com-protocol/cbor.md).

```bash
$ cltool -c /dev/ttyACM0 -cbor-get "{CONFIG_INS: {dynamicModel, rotation, lastPositionUpdateDistanceM}}"
CONFIG_INS:
  rotation:
    - 0
    - 0
    - 0
  dynamicModel: 8
  lastPositionUpdateDistanceM: 1000
```

A GPX connected through an IMX is read by addressing it with `-cbor-dst`. Any part of the filter left out matches every value, so `GPX`, `GPX-1.0` and `GPX-1.0::SN3001291994` all reach the same single GPX. A filter that can match more than one device collects a reply from each:

```bash
$ cltool -c /dev/ttyACM0 -cbor-get "{CONFIG_PORTS: {Port: {SER2: {baudRate}}}, CONFIG_GNSS: {periodMs}}" -cbor-dst=GPX
GPX-1.0::3001291994:
  CONFIG_PORTS:
    Port:
      SER2:
        baudRate: 921600
  CONFIG_GNSS:
    periodMs: 200

$ cltool -c /dev/ttyACM0 -cbor-get "{CONFIG_SYSTEM: {brownOutLevel}}" -cbor-dst=all
IMX-6.0::942741560:
  CONFIG_SYSTEM:
    brownOutLevel: 0
GPX-1.0::3001291994:
  CONFIG_SYSTEM:
    brownOutLevel: 0
```

A write prints `OK`, or the values the device adjusted. With `-cbor-ack=detailed` it prints every value as the device kept it. A write the device refuses prints its status and exits with a non-zero code:

```bash
$ cltool -c /dev/ttyACM0 -cbor-set "{CONFIG_INS: {offset[2]: 0.5}}"
OK

$ cltool -c /dev/ttyACM0 -cbor-set "{ROUTE_FILTER: {0: {ACTION: ALLOW}}}"
ROUTE_FILTER:
  MSG_STATUS: READ_ONLY
```

The IMX owns the configuration of a GPX behind it. A write of a GPX domain addressed to the GPX with `-cbor-dst=GPX` is applied by the IMX on the GPX's behalf and answered under the GPX's name. The IMX keeps its own values for the settings its configuration sets, and prints them as adjusted:

```bash
$ cltool -c /dev/ttyACM0 -cbor-set "{CONFIG_GNSS: {periodMs: 1000}}" -cbor-dst=GPX
GPX-1.0::3001291994:
  CONFIG_GNSS:
    periodMs: 200
```

`-cbor-out` prints every CBOR message sent and received, in CBOR diagnostic notation with registry names (`-cbor-out=raw` for plain diagnostic notation):

```bash
$ cltool -c /dev/ttyACM0 -cbor-out -cbor-get "{CONFIG_SYSTEM: {navPeriodMs}}"
CBOR tx: {MSG_TYPE(0xC000): GET, MSG_REQ_ID(0xC003): 1, CONFIG_SYSTEM(258): [0]}
CBOR rx: {MSG_TYPE(0xC000): REPLY|GET, MSG_SRC_DEV_ID(0xC001): IMX-6.0::942741560, MSG_REQ_ID(0xC003): 1, MSG_TIME_GPS_NS(0xC006): week 2446 tow 336174.470418, CONFIG_SYSTEM(258): {navPeriodMs(0): 5}}
CONFIG_SYSTEM:
  navPeriodMs: 5
```

`-imxFlashCfg` and `-gpxFlashCfg` read and write the binary DIDs, `DID_FLASH_CONFIG` and `DID_GPX_FLASH_CFG`; their usage is unchanged. `-gpxFlashCfg` changes the configuration of a GPX connected through an IMX through the IMX, which applies it to its own copy of the GPX's configuration and then sends it on to the GPX.

Some GPX settings are set by the IMX's own flash configuration: `startupGnssDtMs`, `gnss1AntOffset`, `gnss2AntOffset`, `refLla`, `gnssSatSigConst`, `dynamicModel`, `gnssTimeSyncPeriodMs`, `gnssTimeUserDelay`, `gnssMinimumElevation`, `RTKCfgBits`, `gnssCn0Minimum` and `gnssRtkCn0DynMinOffset`. For a GPX behind an IMX, change these on the IMX, with `-imxFlashCfg` or its domains. A write of the GPX's configuration, through `-gpxFlashCfg` or a GPX domain, keeps the IMX's values for them and applies the other fields.

## Logging with CLTool

The CLTool logs data to file with the following options:

```bash
cltool -c DEVICE_PORT -lon -lt=LOG_TYPE -lp DIRECTORY
```

| Options         | Description                                                  |
| --------------- | ------------------------------------------------------------ |
| `-lon`          | Enable logging.                                              |
| `-lt=LOG_TYPE`  | (Optional) Specifies the [log file type](#log-type). LOG_TYPE can be `raw` (default), `dat`, `csv`, `kml`, or `json`. |
| `-lp DIRECTORY` | (Optional) Specifies the folder where log files are written. The default is `./IS_logs`. |

### Log Type

| Log Type | Description                                                  |
| -------- | ------------------------------------------------------------ |
| `raw`    | Binary file containing the data received over the serial ports, byte for byte. All packets remain in their native form. Used for logging Inertial Sense binary (ISB), NMEA, RTCM3, u-blox UBX binary, SPARTN, and any other packet format. Default file format. ***Recommended for logging all data formats and for post-processing.*** |
| `dat`    | Binary file containing Inertial Sense binary (ISB) DID data sets in "chunk" groups, in the order they appear on the serial port. ***Recommended for post-processing.*** |
| `csv`    | Comma-separated values: plain text file of tabular data, with fields separated by commas and each record on a new line. Easy to import into programs that handle tabular data, such as databases and spreadsheets. |
| `kml`    | Keyhole Markup Language: plain text file containing the device position track, for viewing in Google Earth and other mapping tools. Write only; cannot be replayed. |
| `json`   | JSON: one plain text file per device containing a JSON array of data records from all data sets, one record per line. Parse each file as a single JSON array, not as JSON Lines. |

The following example enables the logger with log type `raw` and sets the output folder:

```bash
./cltool -c /dev/ttyACM0 -lon -lt=raw -lp /media/usbdrive/data
```

## Command Line Options

To display the command-line options, go to the `cltool/build` folder in the SDK and run the CLTool with the help option `-h`:

```bash
./cltool -h
```

## Command Line Options in MS Visual Studio

In the Visual Studio IDE, supply command-line arguments by right-clicking the project in Solution Explorer and selecting **Configuration Properties > Debugging > Command Arguments**.

![Command-line options in Visual Studio](images/2.7.png)
