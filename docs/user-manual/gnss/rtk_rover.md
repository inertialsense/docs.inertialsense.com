# RTK Rover Configuration

## System Configuration

The IMX must be configured as a rover to receive RTK base messages. This can be done with the EvalTool or the CLTool by enabling rover mode.

#### [EvalTool](../software/evaltool.md)

1. Navigate to **Settings > GPS > Rover > RTK**.
2. Set the first drop-down menu to **Positioning (GPS1)**, or to one of the F9P options, depending on the hardware setup.
3. Click **Accept**.
4. Verify that `RTKCfgBits` was set automatically to one of the [rover modes](../com-protocol/DID-descriptions.md#rtk-configuration).

#### [CLTool](../software/cltool.md)

Use the `-imxFlashCfg=RTKCfgBits=0x01` argument to configure the unit as a rover, where `0x01` can be any of the [rover modes](../com-protocol/DID-descriptions.md#rtk-configuration).

## Communications Setup

The IMX automatically parses data arriving on any of its ports and recognizes base correction data. Any communication method that delivers the base corrections to one of the ports is suitable. Several common methods are described below.

### EVB-2 Radio

#### [EvalTool](../software/evaltool.md)

The EVB-2 radio is configured by pressing the **CONFIG** tactile switch until the LED next to it is blue. This enables the radio and configures its settings. See the [Configurations](../hardware/EVB2.md#configurations) and [EVB-2 Connections](../hardware/EVB2.md#evb-2-connections) sections of the [EVB-2](../hardware/EVB2.md) documentation.

1. In the **IMX Parameters** section, verify that the baud rate of the radio serial port (`ser0BaudRate` or `ser1BaudRate`) matches the baud rate of the radio. The Digi XBee Pro SX module on the EVB-2 runs at **115200** baud.
1. Navigate to **Data Sets > `DID_EVB_FLASH_CFG`** and set:
    - `cbPreset` - Set to `0x3` to enable the Digi XBee Pro SX module.
    - `radioPID` - Radio preamble ID. Must match the base radio (`0x0` to `0x9`).
    - `radioNID` - Radio network ID. Must match the base radio (`0x0` to `0x7FFF`).
    - `radioPowerLevel` - Radio output power level (0 = 20 dBm, 1 = 27 dBm, 2 = 30 dBm).
1. Reset the EVB-2. The rover radio setup is complete.

For more information on `DID_EVB_FLASH_CFG`, see [DID Descriptions](../com-protocol/DID-descriptions.md).

<!-- #### EvalTool - Radio to Computer to Rover

1. Navigate to Settings > RTK > Rover Mode.

2. Change the first drop-down menu to "RTK - GPS1."

3. Edit the following fields under "Correction Input":

   - Type = `Serial`

   - Serial Port = `#` Replace the '#' with the COM port number of the radio.

   - Select the desired baud rate. This should match the baud rate the radio is running at.  

4. Press Accept and Rover radio setup is complete.

#### CLTool - Radio to Computer to Rover

Enter the following arguments when running the CLTool executable: 

- `-c #`
  Open the COM port of the IMX. Windows users will use the name of the COM port, e.g. COM7. Linux users must enter the path to the correct COM port, e.g. /dev/ttyUSB0.
- `-baud=#`
  Set the baud rate at which the IMX will receive corrections (Replace # with baud rate number). This number will vary depending on setup. For lower quality radios use of lower baud rates maybe necessary. (ex: 57600).

- `-rover=`
  Specify where format/corrections will come from.
  - `SERIAL:`
    The serial port where the radio is connected. The computer will receive corrections through this port and pass them to the IMX.
  - `RTCM3:`
    Standard data format for RTK corrections.

Example:

```
cltool.exe -flashConfig=rtkCfgBits=0x01 -rover=SERIAL:RTCM3:COM9:57600
```

!!! Note
​	It is recommended that the rover and base station are set to the same baud rate as the radio. This will avoid over-saturating the radio. -->

### NTRIP Client

To receive messages from an NTRIP caster, the rover must be connected to a device with internet access, such as a computer.

#### [EvalTool](../software/evaltool.md)

To set up the rover to receive messages through NTRIP:

1. Navigate to **Settings > RTK > Rover Mode**.
2. Set the first drop-down menu to **RTK - GPS1**.
3. Under **Correction Input**, set:
    - **Type** = `NTRIP`
    - **Address:Port** = `<URL of NTRIP caster>:<port number>`, for example `rtgpsout.unavco.org:2101`
    - **Username/Password** = the username and password of your NTRIP caster account. Some casters do not require them.
    - **Format** = RTCM3 or UBLOX
    - **Mount Point** = the mount point of the caster, for example `P016_RTCM3`
4. Click **Apply**.

#### [CLTool](../software/cltool.md)

With the rover IMX connected to the computer, pass the NTRIP caster URL to the `-rover` argument:

```
-rover=ntrip://username:password@host:port/mountpoint
```

- `username:password@` - The account credentials for the NTRIP caster. Optional; some public NTRIP casters do not require them.
- `host` - The NTRIP caster URL or IP address.
- `port` - The port number provided by the NTRIP caster.
- `mountpoint` - Selects the base station the corrections come from. Provided by the NTRIP caster.

Example:

```bash
cltool.exe -c COM10 -imxFlashCfg=RTKCfgBits=0x01 -rover=ntrip://username:password@rtgpsout.unavco.org:2101/P016_RTCM3
```

### TCP/IP

To receive messages from a base station on a local network, the rover must be connected to a device with network access, such as a computer.

#### [EvalTool](../software/evaltool.md)

1. Navigate to **Settings > GPS1**.
1. Under **Correction Input**, set:
    - **Type** = `TCP`
    - **Address:Port** = `<IP address of base station>:<port number>`, for example `192.168.1.145:2001`
    - **Format** = ublox or RTCM3. u-blox messages require more bandwidth but give better performance.
1. Click **Accept**.

!!! hint
    For **serial ports**, the available COM port numbers are listed in the Settings tab of the EvalTool.

#### [CLTool](../software/cltool.md)

With the rover IMX connected to the computer, pass the base station address to the `-rover` argument:

```
-rover=tcp://IP_address:port
```

- `IP_address` - The IP address of the base station.
- `port` - The port number used by the base station.

Example:

```bash
cltool.exe -c COM10 -imxFlashCfg=RTKCfgBits=0x01 -rover=tcp://100.100.1.100:7777
```

### EVB-2 WiFi

The EVB-2 WiFi module can connect to a TCP/IP base. The EVB-2 stores settings for up to three networks (`wifi[0]`, `wifi[1]`, `wifi[2]`). Follow these steps in the EvalTool:

1. In the **IMX Parameters** section, verify that `RTKCfgBits` was set automatically to `0x00000001`.
1. Navigate to **Data Sets > `DID_EVB_FLASH_CFG`** and set:
    - `cbPreset` - Set to `0x4` to enable the WiFi module.
    - `wifi[0].ssid` - WiFi [0] service set identifier (network name).
    - `wifi[0].psk` - WiFi [0] pre-shared key (network password).
    - `server[0].ipAddr` - Server [0] IP address.
    - `server[0].port` - Server [0] port.
1. Reset the EVB-2. The rover WiFi setup is complete.
