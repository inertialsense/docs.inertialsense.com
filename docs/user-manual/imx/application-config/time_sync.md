# Time Synchronization

## INS & GPS Timestamps

IMX output messages are timestamped in GPS time because GPS time is known immediately after GPS signals are received. Converting GPS time to UTC requires the leap second (GPS-UTC) offset. This value is received periodically (every 12.5 minutes) and is available in the `DID_GNSS1_POS` and `DID_GNSS1_RTK_POS` (`gnss_pos_t`) messages. The offset has been 18 seconds since December 31, 2016 and [can change in the future](https://en.wikipedia.org/wiki/Leap_second).

GPS expresses time and date as an integer week number (starting with the first full week of January 1980) and a time of week (TOW) in seconds. This form is easier for digital systems to work with than the conventional year/month/day, hour/minute/second representation. Most GNSS receivers use it internally and convert to the conventional form for output.

### GPS to UTC Time Conversion

UTC time is found by subtracting the GPS leap seconds from GPS time.

## GPS Time Synchronization

Systems connected to the IMX can be time synchronized using the GPS PPS timepulse signal and any message containing GPS time. The time of the GPS PPS timepulse equals the GPS time of any message received within the following second, rounded down to the whole second. The following pseudocode shows how this is done.

``` C++
// GPS Time Synchronization - Find the difference between local time and GPS time:

// 1. Sample your local time on the rising edge of the GPS PPS timepulse signal.
double ppsLocalTime = localTime();

// 2. Read the GPS time from any message WITHIN ONE SECOND FOLLOWING the GPS PPS timepulse signal.
double gpsTime = readGpsMessageTime();             // within one second after GPS PPS

// 3. Find the difference between the GPS PPS local time and the GPS time rounded down to the
//    nearest second (443178.800 s down to 443178 s, or 443178800 ms down to 443178 s).
double localToGpsTimeTemp = ppsLocalTime - floor(gpsTime);

// 4. Error check to ensure you have a consistent solution
static double localToGpsTimeLast;
double localToGpsTime;

if (fabs(localToGpsTimeLast - localToGpsTimeTemp) < 0.002)        // within 2ms
{
        localToGpsTime = localToGpsTimeTemp;
}
localToGpsTimeLast = localToGpsTimeTemp; // Update history

// Local time can now be converted at any time to GPS time using 'localToGpsTime' difference.
double currentGpsTime = localTime() + localToGpsTime;
```

## Using the Strobe Input Pins

The IMX has several strobe input pins that can be configured to make the IMX report its internal time and full navigation solution at the moment of the trigger.

### Strobe I/O Events

Strobe input and output (I/O) events are used for time and data synchronization.

![IMX Top View](../../images/module_pinout.png)

<center>**_STROBE pins on the IMX Module - Top View_**</center>

### Strobe Input (Time Sync Input)

Strobe inputs timestamp digital events, such as camera shutter signals, on any of the pins labeled STROBE. A STROBE input event occurs when the logic level of a STROBE pin changes. The event can be set to trigger on a rising or a falling edge. An internal 100 kΩ pull-up or pull-down resistor is enabled, depending on the trigger direction, so external pull-up or pull-down resistors are not necessary.

The minimum period between STROBE input pulses is 1 ms. The measurement and timestamp resolution are both 1 ms.

The following pins can be used for STROBE input.

| Signal | Module Pin | EVB-1 Pin              | Rugged Pin  |EVB-2|
| :----: | :--------- | :----------------------|:------------|:-----|
|   G2   | 5          | H2-4                   |12           | H7-6 |
|   G5   | 9          | H6-3                   |             | H7-9 |
|   G8   | 8          | H6-6                   |             | H7-12|
|   G9   | 10         | Button "B"             |             | H7-13|

To use a pin as a strobe input, the I/O must be configured as a strobe input, and the triggering edge must be set with the following bits in `DID_FLASH_CONFIG.ioConfig`.

| Bit Name                             | Bit Value  | Description                    |
| ------------------------------------ | ---------- | ------------------------------ |
| *(IO_CONFIG_STROBE_TRIGGER_HIGH unset)* | 0x00000000 | Trigger strobe on falling edge |
| IO_CONFIG_STROBE_TRIGGER_HIGH        | 0x00000001 | Trigger strobe on rising edge  |

Pushbutton "B" on the EVB asserts a logic low on G9 (pin 10) of the IMX and can be used to test STROBE input.

!!! note
    Holding G9 (pin 10) low at startup enables SPI, which uses G5 (pin 9) and G8 (pin 8), so those pins cannot be used as strobe inputs. If G9 is not held low, its internal pull-up resistor holds it high at startup, and G5 and G8 are available as strobe inputs.

A STROBE input event causes a timestamp message and an INS2 message to be transmitted. The NMEA messages `$PSTRB` and `$PINS2` are sent by default. They are replaced by the binary messages `DID_STROBE_IN_TIME` and `DID_INS_2` when the RMC bit `RMC_BITS_STROBE_IN_TIME` is set for the serial port.

Example:

```c++
rmc_t rmc;
rmc.bits = RMC_BITS_STROBE_IN_TIME;

int messageSize = is_comm_set_data_to_buf(buffer, bufferSize, comm, DID_RMC, sizeof(uint64_t), offsetof(rmc_t, bits), &rmc);
if (messageSize != serialPortWrite(serialPort, buffer, messageSize))
{
    printf("Failed to write RMC message\r\n");
}
```

**`DID_STROBE_IN_TIME` message transmitted following a STROBE input event:**

| Field        | Type     | Description                                               |
| ------------ | -------- | --------------------------------------------------------- |
| week         | uint32_t | Weeks since January 6, 1980                               |
| timeOfWeekMs | uint32_t | Time of week (since Sunday morning) in milliseconds, GMT. |
| pin          | uint32_t | STROBE input pin                                          |
| count        | uint32_t | STROBE serial index number                                |

A STROBE input event also sets the `HDW_STATUS_STROBE_IN_EVENT` (0x00000020) bit of the `hdwStatus` field in the INS output (`DID_INS_1`, `DID_INS_2`, `DID_INS_3`, and `DID_INS_4`), so strobe input events can be identified in the INS output.

#### Troubleshooting Input Strobe

If the STROBE input does not appear to work, use an oscilloscope or fast multimeter to probe the STROBE line and check for the expected 0 V to 3.3 V swing. The following two tests check the strobe source and the IMX strobe input.

**Test 1:** Check that the IMX strobe input is configured correctly and has a high input impedance:

1. Disconnect the strobe source from the IMX. Connect a 1 kΩ resistor as a pull-up between 3.3 V and the IMX strobe input, and measure the strobe input line.
2. Repeat with the resistor as a pull-down between ground and the strobe input, and measure the strobe input line.

This shows whether the IMX strobe input is being driven internally or is not configured correctly. If it is working correctly, the line follows the resistor: +3.3 V with the pull-up and 0 V with the pull-down.

**Test 2:** Check that the strobe source drives correctly:

1. With the IMX strobe input disconnected from the strobe driving circuit, probe the output of the driving circuit and observe the levels it toggles between.
2. Connect a 1 MΩ pull-down resistor from the strobe output to ground and observe the strobe voltage swing.

If the circuit is working correctly, it drives the strobe output from 0 V to +3.3 V despite the 1 MΩ pull-down resistor.

#### Input Voltage Level Shifter

The maximum input voltage on strobe lines (and any other IMX pin) is 3.6 V. Use a level shifter to convert strobe signals larger than 3.3 V. The following figure shows two simple passive level shifters: a Zener diode voltage clamp and a resistor voltage divider.

![3.3 V level shifter circuits](../../images/3_3v_level_shifter.png)

An active, powered level shifter can also be used, and may be necessary in some applications.

### Strobe Output (Preintegrated IMU Period)

The STROBE output feature generates a 1 ms pulse on pin G9, with the leading edge marking the start of the preintegrated IMU (PIMU) integration period. To enable this output, set the `IO_CONFIG_G9_STROBE_OUTPUT_NAV` bit (0x00000020) in `DID_FLASH_CONFIG.ioConfig`. The polarity of the pulse is configured by setting the `IO_CONFIG_STROBE_TRIGGER_HIGH` bit (0x00000001) in the same field.

### Configuring Message Output

By default, a strobe input event makes the IMX output an NMEA [PINS2](../../com-protocol/nmea.md#pins2) message and a [PSTRB](../../com-protocol/nmea.md#pstrb) message containing the timestamp of the strobe event.

To send the binary [DID_INS_2](../../com-protocol/DID-descriptions.md#did_ins_2) and [DID_STROBE_IN_TIME](../../com-protocol/DID-descriptions.md#did_strobe_in_time) messages instead, set the `RMC_BITS_STROBE_IN_TIME` flag in `DID_RMC.bits`.

 
