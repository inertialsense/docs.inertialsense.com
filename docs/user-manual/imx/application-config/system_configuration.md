# System Configuration

See the [Binary Protocol](../../com-protocol/isb.md) page for descriptions of each [flash configuration](../../com-protocol/DID-descriptions.md#did_flash_config) value and [enumeration bit values](../../com-protocol/DID-descriptions.md#enumerations-and-defines).

## Serial Port Baud Rates

The standard UART baud rates on the IMX are 921600, 460800, 230400, 115200, 57600, 38400, 19200, and 9600. At or below 921600 bps, only these baud rates can be used. Above 921600 bps, arbitrary baud rates can be used, as described in the following section.

### High Speed Baud Rates

Non-standard high-speed UART baud rates (>921600 bps) can be set to any value up to 10 Mbps. Because of hardware limitations, the applied baud rate is rounded to the closest available rate, which is reported in `DID_FLASH_CONFIG.serXBaudRate`.

### Baud Rate Configuration

The IMX baud rates are set by the following flash configuration parameters:

| Configuration                   | Description                      |
| ------------------------------- | -------------------------------- |
| `DID_FLASH_CONFIG.ser0BaudRate` | Baud rate for IMX serial port 0 |
| `DID_FLASH_CONFIG.ser1BaudRate` | Baud rate for IMX serial port 1 |
| `DID_FLASH_CONFIG.ser2BaudRate` | Baud rate for IMX serial port 2 |

These parameters can be changed using the EvalTool or the CLTool. The following examples set the IMX serial port 1 baud rate to 460,800 bps.

**EvalTool:** Data Sets > `DID_FLASH_CONFIG.ser1BaudRate` = 460800

**CLTool:**

```bash
cltool -c COM# -imxFlashCfg=ser1BaudRate=460800
```
