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
## 2.1 

# Footnotes
[1] https://en.wikipedia.org/wiki/Protocol_data_unit
