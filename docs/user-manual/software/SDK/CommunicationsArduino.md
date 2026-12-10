# Basic Arduino Communications Example Project

## Interfacing with the IMX over Serial

This example shows how to communicate with the IMX using the Inertial Sense [Binary Communications Protocol](../../com-protocol/isb.md). The example code can be found in the [Inertial Sense SDK Arduino project](https://github.com/inertialsense/inertial-sense-sdk/tree/main/ExampleProjects/Arduino).

!!! important
    [Update](../evaltool.md#update-firmware) the IMX to the [latest firmware](https://github.com/inertialsense/inertial-sense-sdk/releases).

This example demonstrates how to use the Inertial Sense EVB with an Arduino Due. The Due was selected because it has two serial ports: one communicates with the IMX, and the other writes output to the computer through the Serial Monitor.

!!! warning
    The Inertial Sense SDK requires 64-bit double support. 32-bit processors (Arduino Due, Zero, and M0) are supported. 8-bit processors (e.g., Arduino Mega and Uno) are not supported. The [ASCII protocol](../../com-protocol/nmea.md) (not covered in this example) may be used on an 8-bit Arduino.

!!! note
    A [Raspberry Pi](https://www.raspberrypi.com/products/) (similar in price to the Arduino) is a good alternative to the Arduino. The [Binary Communications](CommunicationsBinary.md) and [ASCII Communications](CommunicationsAscii.md) example projects both run on a Raspberry Pi.

## Wiring Guide

![Arduino wiring](images/arduino_uINS.png)

After downloading the [Inertial Sense SDK](https://github.com/inertialsense/inertial-sense-sdk), go to `ExampleProjects/Arduino/ReadIS`. Run `ImportSdkFiles.bat` (Windows) or `ImportSdkFiles.sh` (Linux) to copy the required files from the SDK into the `src/ISsdk` directory. The resulting file structure of the ReadIS Arduino sketch is:

```
|-ReadIS
  | - ImportSdkFiles.bat
  | - ImportSdkFiles.sh
  | - ReadIS.ino
  | - src
    | - ISsdk
      | - data_sets.c
      | - data_sets.h
      | - ISComm.c
      | - ISComm.h
      | - ISConstants.h
      | - rtk_defines.h
      | - core
        | - types.h
    | - hw-libs
      | - printf
        | - printf.c
        | - printf.h
```

??? note "What is an ino file?"
    `.ino` is the Arduino file extension for a sketch. The file contains C++ code.

!!! note
    The tree contains `.c` files. Make sure the toolchain compiles them; otherwise `xxxx is not defined` errors can occur.

## SDK Implementation

The `ReadIS.ino` file is explained below.

### Step 1: Add Includes

The `ISComm.h` header file includes all the other required code. The standard library `stddef.h` file is required for the `offsetof` macro.

```c++
#include "src/ISsdk/ISComm.h"
#include <stddef.h>
```

### Step 2: Create buffers

Next, define a buffer to hold incoming data until a full message arrives. The buffer needs to be twice the size of the largest expected message plus 32 bytes (the worst case, after a bad transmission). This example uses a 1 KB buffer.

```c++
// This buffer is going to be used to hold messages as they come in.
// You can make this 512 size if memory is tight.
static uint8_t s_buffer[1024];
// create an instance to hold communications state
static is_comm_instance_t comm;
```

### Step 3: Serial Port Initialization

```c++
void setup()
{
    // Initialize both serial ports:
    Serial.begin(115200);
    Serial1.begin(115200);

    if (sizeof(double) != 8)
    {
        Serial.println("Inertial Sense SDK requires 64 bit double support");
        while (true)
        {
        };
    }

    Serial.println("initializing");

    // Initialize comm interface - call this before doing any comm functions
    is_comm_init(&comm, s_buffer, sizeof(s_buffer), NULL); // TODO: Use callbacks
    is_comm_enable_protocol(&comm, _PTYPE_INERTIAL_SENSE_DATA);
    is_comm_enable_protocol(&comm, _PTYPE_NMEA);

    // Stop all the broadcasts on the device
    int messageSize = is_comm_write_to_buf(s_buffer, sizeof(s_buffer), &comm, PKT_TYPE_STOP_BROADCASTS_ALL_PORTS, 0, 0, 0, NULL);
    Serial1.write(comm.rxBuf.start, messageSize); // Transmit the message to the inertialsense device

    // Ask for ins_1 message 20 times per second.  Ask for the whole thing, so
    // set 0's for the offset and size
    messageSize = is_comm_get_data_to_buf(s_buffer, sizeof(s_buffer), &comm, DID_INS_1, sizeof(ins_1_t), 0, 1000);
    Serial1.write(comm.rxBuf.start, messageSize); // Transmit the message to the inertialsense device
}
```

The code above initializes communication in these steps:

1. Initialize the serial ports.
2. Tell the communication interface which buffer holds messages and how large it is.
3. Stop all broadcasts on the device.
4. Configure the IMX.
5. Tell the IMX which data to stream, and how often.

To send a command to the IMX, a configuration function writes the command into the buffer and returns the message length. The buffer must then be written to the IMX.

!!! tip
    Use the enumerations in `data_sets.h`, such as `RTK_CFG_BITS_ROVER_MODE_RTK_POSITIONING`, to configure the device. This improves readability and reduces the chance of errors.

This example streams the `DID_INS_1` message. All available messages are defined as C structs in `data_sets.h`.

### Step 4: Handle Received Data

```c++
void loop()
{
    // Read from port 1, and see if we have a complete inertialsense packet
    if (Serial1.available())
    {
        uint8_t inByte = Serial1.read();
        // This function returns the DID of the message that was just parsed, we can then point the buffer to
        // the right function to handle the message.  We can use a cast to interpret the s_buffer as the
        // kind of message that we received.
        uint32_t message_type = is_comm_parse_byte(&comm, inByte);
        switch (message_type)
        {
        case _PTYPE_INERTIAL_SENSE_DATA:
            switch (comm.rxPkt.dataHdr.id)
            {
            case DID_NULL:
                break;
            case DID_INS_1:
                handleINSMessage((ins_1_t *)(comm.rxPkt.data.ptr));
                break;
            default:
                Serial.print("Got an unexpected message DID: ");
                Serial.println(message_type, DEC);
            }
        }
    }
}
```
Every byte received from the IMX is passed to the `is_comm_parse_byte` function, which collects bytes until the buffer holds a complete message and then decodes it. Once a full message is received, the function identifies the message type so it can be handled. The simplest way to handle messages is a `switch` statement, as shown above, with a separate handler function for each message type.

The INS message handler prints the LLA position and Euler angle attitude to the Serial Monitor. Other representations of position and attitude are available in the other `DID_INS_x` messages.

```c++
static void handleINSMessage(ins_1_t *ins)
{
    Serial.print("Lat: ");
    Serial.print((float)ins->lla[0], 6);
    Serial.print("\t");
    Serial.print(", Lon: ");
    Serial.print((float)ins->lla[1], 6);
    Serial.print("\t");
    Serial.print(", Alt: ");
    Serial.print((float)ins->lla[2], 2);
    Serial.print("\t");
    Serial.print(", roll: ");
    Serial.print(ins->theta[0] * C_RAD2DEG_F);
    Serial.print("\t");
    Serial.print(", pitch: ");
    Serial.print(ins->theta[1] * C_RAD2DEG_F);
    Serial.print("\t");
    Serial.print(", yaw: ");
    Serial.print("\t");
    Serial.println(ins->theta[2] * C_RAD2DEG_F);
}
```
