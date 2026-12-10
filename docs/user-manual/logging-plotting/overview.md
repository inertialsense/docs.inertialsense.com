# Data Logging/Plotting

The EvalTool, CLTool, and SDK (C++) can record data in binary, comma-separated values (CSV), and KML file formats. Logs are used to store, replay, and analyze data.

## Data Log Types

### Comma Separated Values (`*.csv`)

The comma-separated values (`.csv`) file format can be imported into many software packages, including Excel, MATLAB, and Python.

### KML (`*.kml`)

KML is a file format for displaying geographic data in an Earth browser such as Google Earth.

### Binary Data Log (`*.raw` and `*.dat`)

<table>
<tr>
    <td></td>
    <td><b>Raw Logger (*.raw)</b></td>
    <td><b>Serial Logger (*.dat)</b></td>
</tr>
<tr>
    <td><b>Description</b></td>
    <td>Data stored byte for byte as it appears on the serial port, without parsing or removing packet headers and footers. This is the default CLTool log type.</td>
    <td>Stores data to file in the same order it was passed to the logger.</td>
</tr>
<tr>
    <td><b>Advantages</b></td>
    <td>Logs all data and packet formats. Preserves all data in its original form as communicated over the serial port. Can be logged by writing serial port data to a file, with no parsing.</td>
    <td>Optimized for real-time data logging.</td>
</tr>
<tr>
    <td><b>Source File</b></td>
    <td>DeviceLogRaw.h / .cpp</td>
    <td>DeviceLogSerial.h / .cpp</td>
</tr>
<tr>
    <td><b>File extension</b></td>
    <td>.raw</td>
    <td>.dat</td>
</tr>
</table>


## Binary Data Log Format

This section describes the Inertial Sense binary data log types, raw data and serial data (`.raw` and `.dat` file extensions). A `.dat` data log file is composed of data containers known as chunks. Each chunk contains a header, a sub-header, and data.

### File

The data log file name has the format `LOG_SNXXXXX_YYYYMMDD_HHMMSS_CNT.dat`, which contains the device serial number, date, time, and log file count. A serial data log consists of files that each contain a series of data chunks.

![Data log file](../images/DataLogFile.png)

The log files use the following standard data types:

<table>
<tr>
    <td>U32</td>
    <td>unsigned int</td>
</tr>
<tr>
    <td>U16</td>
    <td>unsigned short</td>
</tr>
<tr>
    <td>S8</td>
    <td>char</td>
</tr>
<tr>
    <td>U8</td>
    <td>unsigned char</td>
</tr>
</table>

### Chunk

The data log file is composed of chunks. A chunk is a data container for organizing, handling, and parsing data in a file. A chunk starts with a header that contains a unique marker, and ends with the stored data.

![Chunk](../images/Chunk.png)

### Chunk Header

The header at the start of each chunk is as follows:

![Chunk header](../images/ChunkHeader.png)

The C structure of the chunk header is:

```c
//!< Chunk Header
#pragma pack(push,1)
struct sChunkHeader
{
    uint32_t marker;           //!< Chunk marker (0xFC05EA32)
    uint8_t  version;          //!< Chunk Version
    uint8_t  dataOffset;       //!< offset from this position until the start of the chunk data
    char     protocolVersion[2]; //!< major/minor version of the underlying line/protocol
    char     name[4];          //!< Chunk name
    char     invName[4];       //!< Bitwise inverse of chunk name
    uint32_t dataSize;         //!< Chunk data length in bytes
    uint32_t invDataSize;      //!< Bitwise inverse of chunk data length
    uint32_t grpNum;           //!< Chunk Group Number: 0 = serial data, 1 = sorted data...
    uint32_t devSerialNum;     //!< Device serial number
    uint16_t portId;           //!< Device port id
    uint16_t portType;         //!< Device port type
    char     fwVersion[4];     //!< Device firmware version
};
#pragma pack(pop)
```

### Chunk Data

The chunk data is defined for the `.dat` file type.

![Chunk data](../images/ChunkData.png)

### Data Set Header

The data set header is used for the `.dat` file type.

![Data set header](../images/DataSetHeader.png)
