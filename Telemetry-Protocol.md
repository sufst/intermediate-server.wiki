<p align="center">
<strong><a href="https://github.com/sufst/intermediate-server/wiki">Home</a></strong>
|
<strong><a href="https://github.com/sufst/intermediate-server/wiki/Telemetry-Protocol">Protocol</a></strong>

# 1. Overview
This Telemetry Protocol page covers the latest implemented communication protocol between the car and the intermediate server and the intermediate server and the front-end GUI.

The protocol is designed to be simple and robust. To achieve this, there are several constraints to the protocol.
* No external library is required to implement the protocol.
* The protocol is deterministic. The features, such as the sensors contained within the protocol, are determined at compile-time and not run-time.
* The protocol is split into _frames_ which are responsible for a set of defined features.
* The maximum size of a protocol frame is 128 bytes to match the maximum size of an XBee frame.
* The protocol contains _sequence numbers_ to determine if frames are dropped during transport.

Because each frame is limited to a maximum of 128 bytes, there can only be a set number of data fields per frame. Assuming each data field is 4 bytes long, then a theoretical maximum of 128/4 = 32 data fields can be contained with a single frame. However, because there are overheads in each frame to contain the header fields, this number is realistically around 28 data fields per frame.

# 2. The Frames
There are several protocol frames, known formally as Protocol Data Units (PDUs) [1] which correspond to each of the different groups of input-outputs:
* Application Core PDU (ACPDU) - Responsible for core sensors which are required for the car to run at all.
* Application Aero PDU (AAPDU) - Responsible for the aero related IO.
* Application Diagnostic PDU (ADPDU) - Responsible for diagnostic IO or systems statuses.
* Application Power-Train PDU (APPDU) - Responsible for power train related IO.
* Application Suspension PDU (ASPDU) - Responsible for suspension related IO.
* Application Misc PDU (AMPDU) - Responsible for miscellaneous IO.

The makeup of the Frames will be detailed in the following sections in a pseudo format. The pseudo format allows the frames to be detailed in a more human-readable format which can then be ported to a specific programming language for its implementation. The pseudo format can be read as the following:
```
<frame_name>
{
    <field_type> <field_name>;
}
```
The `C` `struct` corresponding to this would look like:
``` C++
typedef struct <frame_name>_s
{
    <field_type> <field_name>;
} <frame_name>_t;
```
The `JSON` corresponding to this would look like:
``` Python
{
    field_name: field_type
}
```

Note on <field_type>:
* char = 1 byte.
* short = 2 bytes.
* int = 4 bytes.
* float = 4 bytes.

## 2.1 Frame Header
Each of the Frames contains a header that details information about the frame. The use of a header allows for the decoding of the frame on the receiving end and also identify crucial information about the frame itself and network conditions. The header is always the first field in a PDU.

```
header
{
    unsigned char   start_byte;
    unsigned char   frame_type;
    unsigned int    seq_num;
    unsigned short  length;
}
```
* `start_byte` - A start byte is a deterministic byte which is used for validating that this is the start of a new frame. For our use, the `start_byte` is always `0x01`.
* `frame_type` - A `type` byte is required in any protocol with multiple frames to allow for the identification of which frame this message relates to. Taking the Frames detailed above in section 2 in numerical order, this gives the types of the frames to be: `ACPDU = 0x01`, `AAPDU = 0x02`, `ADPDU = 0x03`, `APPDU = 0x04`, `ASPDU = 0x05`, and `AMPDU = 0x06`.
* `seq_num` - A sequence number field is a unique number to each message usually in increasing numerical order. The sequence number is utilised by a server to determine if any messages have been lost during transport. Then, if a message has been detected as lost, by a jump in sequence numbers during message reception, the server can request a repeat of a sequence number if the client keeps a buffer of sent messages for resending.

## 2.2 Application Core PDU (ACPDU)
The ACPCU contains the data fields which are crucial to the operation of the car. Therefore, the ACPDU frame is the most important frame in regard to its data fields and must be prioritised over any other frame in the event of network congestion. 
```
ACPDU
{
    header         header;
    unsigned short rpm;
    signed short   water_temp_c;
    unsigned short tps_perc;
    unsigned short battery_mv;
    unsigned short external_5v_mv;
    unsigned short fuel_flow;
    signed short   lambda;
    signed short   speed_kph;
}
```
* `header` - The header as detailed in section 2.1.
* `rpm` - The engine RPM.
* `water_temp_c` - The water temperate in degree C.
* `tps_perc` - The Throttle-position sensor in percentage.
* `battery_mv` - The Battery voltage in mV.
* `external_5v_mv` - The external 5V supply in mV.
* `fuel_flow` - The engine fuel flow rate.
* `lambda` - The lambda sensor reading.
* `speed_kph` - The cars speed in KPH.

## 2.3 Application Aero PDU (AAPDU)
## 2.4 Application Diagnostic PDU (ADPDU)
## 2.5 Application Power-Train PDU (APPDU)
## 2.6 Application Suspension PDU (ASPDU)
## 2.6 Application Misc PDU (AMPDU)


# Footnotes
[1] https://en.wikipedia.org/wiki/Protocol_data_unit
