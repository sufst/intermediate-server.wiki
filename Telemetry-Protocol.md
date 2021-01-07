<p align="center">
<strong><a href="https://github.com/sufst/intermediate-server/wiki">Home</a></strong>
|
<strong><a href="https://github.com/sufst/intermediate-server/wiki/Telemetry-Protocol">Protocol</a></strong>

# 1. Overview
This Telemetry Protocol page covers the latest implemented communication protocol between the car and the intermediate server and the front-end GUI.

The protocol is designed to be simple and robust. To achieve this, there are several constraints to the protocol.
* No external library is required to implement the protocol.
* The protocol is deterministic. The features, such as the sensors contained within the protocol, are determined at compile-time and not run-time.
* The protocol is split into _frames_ which are responsible for a set of defined features.
* The maximum size of a protocol frame is 128 bytes to match the maximum size of an XBee frame.
* The protocol contains _sequence numbers_ to determine if frames are dropped during transport.

Because each frame is limited to a maximum of 128 bytes, there can only be a set number of data fields per frame. Assuming each data field is 4 bytes long, then a theoretical maximum of 128/4 = 32 data fields can be contained with a single frame. However, because there are overheads in each frame to contain the header fields, this number is realistically around 28 data fields per frame.

# 2. The Frames
There are several protocol frames, known formally as Protocol Data Units (PDUs) [1] which correspond to each of the different groups of input-outputs:
* Application Initial PDU (AIPDU) - Responsible for detailing to the intermediate server the client's details.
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
    <field_enum>: field_type
}
```

Note on <field_type>:
* char = 1 byte.
* short = 2 bytes.
* int = 4 bytes.
* float = 4 bytes.
* enum = 1 byte.
* string = n bytes.

## 2.1 Frame Header
Each of the Frames contains a header that details information about the frame. The use of a header allows for the decoding of the frame on the receiving end and also identify crucial information about the frame itself and network conditions. The header is always the first field in a PDU.

```
header
{
    unsigned char   start_byte;
    enum            frame_type;
    unsigned int    seq_num;
    unsigned int    epoch;
    unsigned short  length;
}
```
* `start_byte` - A start byte is a deterministic byte which is used for validating that this is the start of a new frame. For our use, the `start_byte` is always `0x01`.
* `frame_type` - A `type` byte is required in any protocol with multiple frames to allow for the identification of which frame this message relates to. Taking the Frames detailed above in section 2 in numerical order, this gives the types of the frames to be: `AIPDU`: 1, `ACPDU`: 2, `AAPDU`: 3, `ADPDU`: 4, `APPDU`: 5, `ASPDU`: 6, and `AMPDU`: 7.
* `seq_num` - A sequence number field is a unique number to each message usually in increasing numerical order. The sequence number is utilised by a server to determine if any messages have been lost during transport. Then, if a message has been detected as lost, by a jump in sequence numbers during message reception, the server can request a repeat of a sequence number if the client keeps a buffer of sent messages for resending.
* `epoch` - An epoch, timestamp, field, is crucial in data-acquisition protocols because it allows the data aggregator (here the server) to determine the time the data fields were captured at. Taking the epoch at the server upon reception is not accurate because of the delays in the network transport. Thus, it should be provided by the data-acquisition system itself. While we are grouping all capture times as a single epoch which will inherently be more inaccurate than timestamping each sensor capture time, the added size overhead of adding a timestamp per sensor is not worth it here for the ~10s of milliseconds inaccuracy.
* `length` - The length in bytes of the corresponding PDU.

NOTE: The JSON formatted header does not contain a `start_byte` or `length` field because the PDUs are surrounding by brackets (they are dictionaries) `{...}`.

## 2.2 Application Initial PDU (AIPDU)
The AIPDU is sent once upon the initial connection to the intermediate server to detail what type of client is connecting. The use of an initial detailing frame is required for the intermediate server to know whether it should expect data from the client (in the case of the Car or Car Emulator) or route received data to the client (in the case of the GUI applications).
```
AIPDU
{
    header              header;
    enum                client_type;
    unsigned int        sw_ver;
    string              client_name;
}
```
* `header` - The header as detailed in section 2.1.
* `client_type` - An enum of the type the client is: `CAR`: 1 - The client is the car's telemetry system, `CAR_EMULATOR`: 2 - The client is a car emulator, `GUI`: 3 - The client is a GUI application.
* `sw_ver` - A numerical value indicating the build of software the client is running for their respected client type.
* `client_name` - A string name to represent the unique name of the client for logging and identification (The length of the string is determined by its current byte location and the length of the frame)

## 2.3 Application Core PDU (ACPDU)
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

## 2.4 Application Aero PDU (AAPDU)
```
AAPDU
{
    header         header;
    unsigned short evo_scanner1;
    unsigned short evo_scanner2;
    unsigned short evo_scanner3;
    unsigned short evo_scanner4;
    unsigned short evo_scanner5;
    unsigned short evo_scanner6;
    unsigned short evo_scanner7;
}
```
* `header` - The header as detailed in section 2.1.
* `eco_scanner#` - The output of the Evo scanner channel #.

## 2.5 Application Diagnostic PDU (ADPDU)
```
ADPDU
{
    header         header;
    enum           ECU_status;
    enum           engine_status;
    enum           battery_status;
    enum           car_logging_status;
}
```
* `header` - The header as detailed in section 2.1.
* `ECU_status` - An enum to detail the current state of the ECU: `DISCONNECTED`: 1 - The ECU is not connected or is not outputting CAN data `CONNECTED`: 2 - The ECU is connected and outputting CAN data.
* `engine_status` - An enum to detail the current state of the engine: `OFF`: 1 - The engine is not currently running (RPM is 0) `IDLE`: 2 - The engine is idle (RPM in the idle range) `ACTIVE`: 3 - The engine is active (RPM is above the idle range)
* `battery_status` An enum to detail the current state of the battery: `DISCONNECTED`: 1 - The battery is disconnected (Voltage is 0) `LOW`: 2 - The battery is connected but voltage is low (Voltage is less than a threshold 7V) `HEALTHY`: 3 - The battery is connected and voltage is normal (Voltage is more than a threshold 7V)
* `car_logging_status` - An enum to show the state of the car logging system: `OFF`: 1 - The car logging system is not logging `RUNNING`: 2 - The car logging system is actively logging data.

## 2.6 Application Power-Train PDU (APPDU)
``` 
APPDU
{
    header         header;
    unsigned short injection_time;
    unsigned short injection_duty_cycle;
    unsigned short lambda_pid_adjust;
    unsigned short lambda_pid_target;
    unsigned short advance;
}
```
* `header` - The header as detailed in section 2.1.
* `injection_time` - The engine injecting timing.
* `injection_duty_cycle` - The engine injecting duty cycle.
* `lambda_pid_adjust` - The lambda PID adjustment value.
* `lambda_pid_target` - The lambda PID target value.
* `injection_duty_cycle` - The engine injecting duty cycle.

## 2.7 Application Suspension PDU (ASPDU)
```
ASPDU
{
    header         header;
    signed short   ride_height_fl_cm;
    signed short   ride_height_fr_cm;
    signed short   ride_height_flw_cm;
    signed short   ride_height_rear_cm;
}
```
* `header` - The header as detailed in section 2.1.
* `ride_height_fl_cm` - The front-left ride height sensor in cm.
* `ride_height_fr_cm` - The front-right ride height sensor in cm.
* `ride_height_flw_cm` - The front-left-wheel ride height sensor in cm.
* `ride_height_rear_cm` - The rear ride height sensor in cm.

## 2.8 Application Misc PDU (AMPDU)
```
ASPDU
{
    header         header;
    signed int     lap_timer_s;
    signed short   accel_fl_x_mg; 
    signed short   accel_fl_y_mg; 
    signed short   accel_fl_z_mg; 
}
```
* `header` - The header as detailed in section 2.1.
* `lap_timer_s` - The lap timer interrupt trigger time in seconds.
* `accel_fl_x_mg` - The front-left accelerometer x-axis reading in mg.
* `accel_fl_y_mg` - The front-left accelerometer y-axis reading in mg.
* `accel_fl_z_mg` - The front-left accelerometer z-axis reading in mg.

# Footnotes
[1] https://en.wikipedia.org/wiki/Protocol_data_unit
