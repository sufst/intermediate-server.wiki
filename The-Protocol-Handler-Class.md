# 1. Introduction
This wiki page aims to cover the design, implementation, and the using of the `Protocol` handler class located in `protocol.py`. To try and make the material on this page accessible for people of varying degree of experience in protocols and networking, this page will only include the bare-minimal to understand how the class works. For people who are wanting more details on how the libraries and technologies used work, links will be provided to their corresponding documentation for further reading.

The intended flow of this wiki page is as follows: Background will cover the intent and rationale of why the `Protocol` handler exists and the required background knowledge to understand its underlying implementation. High-level Diagrams will provide a visual representation of the implementation and for some, this will be enough to understand how the class is implemented. How it Works covers the high-level diagrams in an explanatory fashion and provides more details and links to outside material. How to Use it covers how to use the `Protocol` classes API. 
# 2. Background.
The `Protocol` class originated from the early development of the intermediate server and the car and GUI emulators. Before the development of the class, there was a significant number of copied-pasted code between the three applications for handling the protocol on the different data-link layers (XBee, Sockets with raw frames, and Sockets with JSON frames). Therefore, the `Protocol` class aimed to incorporate the data-link layers into a single API which could be used with all three applications. 

# 3. High-level Diagrams.
<p align="center">
[[images/Protocol.svg]]

# 4. How it Works.
# 5. How to Use it.