# 1. Introduction
The Intermediate server project covers the design, implementation, and testing of the SUFST Intermediate server along with the car telemetry protocol and the front-end RESTful API.

The purpose of the intermediate server project is the following:
- Re-design the SUFST telemetry communication protocol for easier use for the less experienced members of the team. However, the robustness and integrity of the protocol must be kept.
- Design, implement, and test an Intermediate server based on Python 3.7+ that is responsible for the receiving, translation, staging, and proving a RESTful API for accessing car sensor data.
- Incorporate both an XBee and socket reception sub-system that will allow for the reception of telemetry protocol frames over both XBee and Ethernet (or any socket-based data link).
- Be a black-box application that is hosted on a Windows or Linux system to provide the required translation services for the front-end GUI application.

# 3. What are the Deliverables
- A simplified telemetry and RESTful communication protocol.
- A black-box intermediate server which translates the telemetry communication protocol from an Xbee or socket input to a RESTful output API.

# 4. Known Python Issues
- For anyone trying to clone the repo and run the server code, there is a bug in the Digi-xbee library that will cause `mode.py` to not compile with Python3.9.x (and maybe earlier versions)
- As of December 29th 2020, this has been fixed and merged in the official repo's master branch [here](https://github.com/digidotcom/xbee-python) but not yet added released. 
- It is suggested to not install Digi-xbee with pip and rather manually install the lib files from the master branch (or use Python 3.7, the official Python version for the server).

# 5. Show Runners
- Lead: @Nathanrs97
- Overseers: @lebedys @maxobrien 