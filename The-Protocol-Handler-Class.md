# 1 NOTE: THIS PAGE IS OUT OF DATE

# 1. Introduction
This wiki page aims to cover the design, implementation, and the using of the `Protocol` handler class located in `protocol.py`. To try and make the material on this page accessible for people of varying degree of experience in protocols and networking, this page will only include the bare-minimal to understand how the class works. For people who are wanting more details on how the libraries and technologies used work, links will be provided to their corresponding documentation for further reading.

The intended flow of this wiki page is as follows: Background will cover the intent and rationale of why the `Protocol` handler exists and the required background knowledge to understand its underlying implementation. How it Works covers the high-level diagrams in an explanatory fashion and provides details and links to outside material. How to Use it covers how to use the `Protocol` classes API. 
# 2. Background.
The `Protocol` class originated from the early development of the intermediate server and the car and GUI emulators. Before the development of the class, there was a significant number of copied-pasted code between the three applications for handling the protocol on the different data-link layers (XBee, Sockets with raw frames, and Sockets with JSON frames). Therefore, the `Protocol` class aimed to incorporate the data-link layers into a single API which could be used with all three applications. 

# 3. How it Works.
The high-level design of the Protocol handler is split into three distinct sections: The application callbacks, the protocol handler, and the protocol factories. Each of these will be explained further after we first look at the high-level UML of the system. 
## 3.1. High-level Flow
Below shows the high-level flow of the system and its main asynchronously callbacks: On connection made to the peer, On data received (PDU) from the peer, Send a PDU to the peer, and On connection lost to the peer. 
<p align="center">
[[images/Protocol.svg]]

NOTE: The above diagram for aiding with an initial understanding. The exact flow is more complex and will be covered later.
 * `Initialisation`: The application creates the `Protocol` singleton instance and configures the type of Protocol the application will be handling: `XBee` (in the case of the Car emulator), `Server` (In the case of the intermediate server [This spawns both an `XBee` and a `Client` factory together]), and `Client` (In the case of the GUI emulator). Further details on how these factories operate will be covered later.
* `Connection Made`: When an underlying factory (there can be more than one factory operational at a time) establishes a connection to its peer, it invokes the `on_connection` API of the `Protocol` which in turns invokes the application `on_connection` handler with the factory as the argument. The factory argument is required on all Application API invokes to inform the Application which factory the asynchronous events are coming from.
* `Data Received`: When an underlying factory receives data from its peer, it invokes the `data_received` API to notify the `Protocol` that potential PDUs have been received. The `Protocol` takes the received data and attempts to decode it with the use of the `Packet` classes API (more on this later) into valid protocol frames (such as AIPDI and ACPDIs). Because the underlying factory may be operating on a data-link of `raw` or `JSON` formatted frames, the `_decode_data` functionality determines the frame type based on the makeup of the received data start byte (`0x01` for `raw` and anything else for `JSON`).
* `Send PDU`: When the application wants to write a PDU to the peer a `factory` is associated with, it uses the `write_pdu` API (such as `write_aipdu` to write an AIPDU frame). The application simply specifies the `factory` and the PDUs data fields for the wanted `write_pdi` API function and the `Protocol` handles the encoding and transport to the peer. Whilst it is not shown in the diagram above, the encoding type (`raw` or `JSON`) is determined automatically here for the `factory` because the format is identified during the initial handshake of `AIPDUs` with the peer (Peers do not change their PDU format during operation).
* `Connection Lost`: If a `factory` identifies that it has lost connection to its peer (either through a socket error raised or other means), it invokes the `on_lost` API to notify the `Protocol` that is has lost connection. The `Protocol` then, in turn, will notify the application through the applications `on_lost` callback.

## 3.2 Abstration
If it is not yet obvious why the three layers (Application callbacks, Protocol, and Factory) exist, it is because they supply useful abstraction of the underlying operations which do to concern the given layer. If these layers sound familiar to the `OSI` model ([OSI Wikipedia](https://en.wikipedia.org/wiki/OSI_model)) to you, then that is because you are correct. These layers can be seen to represent the following OSI layers: 
* Layer 7 (application) is seen as the application callbacks.
* Layer 6 (presentation) can be seen as the `Protocol` class.
* Layer 5 (session) can be seen as the `factory`.
* Layers 5 and below can be seen as the underlying data-link implemented within the factories.

## 3.3 Asynchronous Operation
At this stage, you may be wondering "Why are they called factories?". Using the term _factory_ is not a coincidence and is quite complex to explain, but let us see how far we get because it involves understanding how Python works at a fundamental level (how it computationally carries out its programs). If you are not familiar with how operating systems or asynchronous IO operate, then this section may be hard to grasp, but bear with it. 

For people who are experienced in these fields and want the TLDR, the term factory is from the Python 3 `asyncio` module, more specifically the [transport factory](https://docs.python.org/3/library/asyncio-protocol.html). The `asyncio` transport factories are implemented as the underlying socket transports for the `Protocol` class because they are asynchronous through `asyncio` and thus no multi-threading is required for multiple clients, removing the overhead of the Python Global-Interpreter-Lock (`GIL`). To keep in line with the `asyncio` single-threaded asynchronous behaviour, the other data-link layers, such as the `XBee`, is implemented in a similar `asyncio` API fashion to the `asyncio` `transport` API to keep them some-what interchangeable for the `Protocol` class to create the required asynchronous factory with little difference in the flow. 

Expanding the TLDR into more manageable chunks. The `Protocol` class uses the Python 3 `asyncio` module for the handling of the underlying IO (socket and XBee operations). The `asyncio` module allows for the scheduling of different [coroutine](https://en.wikipedia.org/wiki/Coroutine) on a single OS thread. Thus, it is a form of [Cooperative Multitasking](https://en.wikipedia.org/wiki/Cooperative_multitasking). 

The rationale for why doing multitasking on a single thread in Python is more efficient than using multiple threads to do the same work, is because of the Python Global-Interpreter-Lock, known as the `GIL`. If you do not know what the `GIL` is, it is a mutex within the Python Interpreter (the low-level OS process which is interpreting your Python script and executing it) which locks the low-level resources (such as variables and socket objects) whenever the python script is accessing them. As you can imagine, even if you have multiple threads (which require overheads in context switching from the OS), only one thread can access a low-level resource at a time in Python, making the multi-threading basically worthless (if you are accessing the same low-level resource from them). Further reading of the `GIL` is [here](https://realpython.com/python-gil/).

While `asyncio` does not solve the issue of the `GIL`, it solves the issue of the overheads of context switching when using threads (which are extensive, see this [video](https://www.youtube.com/watch?v=Obt-vMVdM8s&feature=youtu.be)) as we execute our cooperative tasks in the same thread. If you have done an OS module before, then you would be aware that [deadlock](https://en.wikipedia.org/wiki/Deadlock) is a concern here (and it definitely is). Deadlock (In this context means the thread becomes stuck because the running task is infinitely waiting for a resource to become available but it does not [yield](https://en.wikipedia.org/wiki/Yield_(multithreading)) to the task which is going to release it) is quite easy to prevent provided you know how the software's cooperative multitasking is implemented (or going to be implemented. 

Before you read ahead of how the cooperative multitasking is set up in `Protocol`, you should read through this [guide](https://realpython.com/async-io-python/) on how `asyncio` operates. A TLDR is that `asyncio` setups an _Event Loop_ in a thread (usually the `main` thread but you can select a different thread should you want). The event loop is where the coroutines, defined by the keyword `async` in function declarations `def`, run. Only a single coroutine is able to run at a single time. Therefore, the coroutines must yield to each other at certain points in its execution (or when a coroutine comes to an end) to allow the other coroutines to get execution time on the processor. 

Back to the original question that started all this intense OS and multitasking details, "Why are they called factories?". In `asyncio`, a `factory` is an asynchronous API wrapper around a Python [socket](https://docs.python.org/3/library/socket.html). If you are not familiar with sockets (sockets are low-level network access APIs on an OS to the underlying OS network stack, not to be confused with [WebSockets](https://en.wikipedia.org/wiki/WebSocket) which is a high-level network communication API built on low-level sockets and HTML), then the Python [Sockets HOWTO](https://docs.python.org/3/howto/sockets.html) is a good place to start. The `asyncio` `factory` API is nice because it handles the yielding of the underlying `socket` operations to ensure the `socket` does not deadlock so additional asynchronous coroutines can be implemented with ease. To keep uniformity in the _session_ layer API of the software, as you require a separate session per connection (Here the connection can be XBee or socket), the term `factory` was adopted for an instance of a connection (whether it be XBee or a socket connection). Moreover, the `asyncio` `factory` API was adopted for all factories (no matter the underlying data-link type) to ensure compatibility between the different data-link types and the `Protocol` class. The API is:
* `connection_made`: The factory has established a connection to its peer.
* `data_received`: The factory has received data from its peers.
* `write`: Write data to the factory's peer.
* `connection_lost`: The factory has lost connection to its peer.

## 3.4 The Asynchronous Operation of the Factories
The High-Level Client Coroutine Activity figure below shows the coroutine execution activity on the `Protocol` thread's event loop of a single socket client (Using the same generalisation of function calls based on the high-level flow shown previously). Whilst the `XBee` factory is similar (from the factory level onwards), the `Digi-xbee` library used for the low-level XBee data handling causes some extra steps required (These are described after the figure). The `Protocol` threads `asyncio` event loop can be seen on the right-side and how the event loops execution is taken up by the API.
<p align="center">
[[images/asyncio_loop_client.svg]]

The XBee factory is a simple API wrapper around the Digi-xbee library so the standardized `asyncio` Factory API is used to communicate with the Digi-xbee library. The main thing to note here is that the digi-xbee library asynchronous receive callback is used to handle any received data from the attached XBee. The problem with the asynchronous callback is that the digi-xbee library invokes it from another thread. Therefore, you cannot simply invoke the `data_receive` API from the callback as the underlying `asyncio` event loop the `Protocol` class is using is not running on that thread. Thus, the digi-xbee receive callback invokes an `async` function (coroutine) in the XBee factory `on_xbee_receive_async` through the threadsafe run coroutine function `asyncio.run_coroutine_threadsafe`. Now, the execution is back on the `Protocol`'s thread and the `asyncio` event loop is being used to handle the XBee received data in the same way as a `socket` factory would.

# 4. How to Use it.
The `Protocol` class has a simple API that is split into three sections: Initialisation, writing PDUs and receiving PDUs through callbacks. 

The class `__init__` has the following arguments:
* `callbacks`: `ProtocolCallbacks` - These are the callbacks for any received PDUs or connection changes, stored in an instance of the `ProtocolCallbacks` class. The `ProtocolCallbacks` has the following callback functions that must be overwritten by the using application: `on_connection`, `on_lost`, `on_aipdu`, `on_acpdu`, `on_aapdu`, `on_adpdu`, `on_appdu`, `on_aspdu`, `on_ampdu`. 
* `protocol_type`: `int` - This is the underlying connection type that the `Protocol` instance will use. The options are: `SOCKET`, `XBEE`, and `SERVER`.
* `event_loop`: `asyncio.AbstractEventLoop` - This is the `asyncio` event loop the `Protocol` instance should run on.
* `ip`: `str` - The IP to connect to if protocol type is `SOCKET`, or the IP to host on if the protocol type is `SERVER`.
* `port`: `int` - The port to connect to if protocol type is `SOCKET`, or the port to host on if the protocol type is `SERVER`.
* `com`: `str` - The com port to connect to if the protocol type is `XBee` or `SERVER`.
* `baud`: `int` - The baud rate for the com port to connect to if the protocol type is `XBee` or `SERVER`.
* `mac`: `str` - The MAC address of the peer XBee device to send data to if the protocol type is `XBee` or `SERVER`.
* `pdu_format`: `int` - The format of the PDUs (`raw` or `JSON`) if it is known in advance.
* `verbose`: `str` - The verbose level for the `Protocol` logger instance.

Once a `Protocol` instance has been made, it can be run by invoked the instances `run()` function. The `run()` function starts the internal `async` `_run` function on the given event loop. During operation, the callbacks are invoked depending on the `protocol_type` and the given scenarios:
* `on_connection` - `SERVER`: A new connection has been established with a socket client OR the XBee has been attached to. `SOCKET`: The connection to the server has been established. `XBee`: The XBee has been attached to.
* `on_lost` - `SERVER`: The connection to the socket client has been lost OR the connection to the attached Xbee has been lost. `SOCKET`: The connection to the server has been lost. `XBee`: The connection to the attached Xbee has been lost.
* `on_aipdu` - An AIPDU frame has been received.
* `on_acpdu` - An ACPDU frame has been received.
* `on_aapdu` - An AAPDU frame has been received.
* `on_adpdu` - An ADPDU frame has been received.
* `on_appdu` - An APPDU frame has been received.
* `on_aspdu` - An ASPDU frame has been received.
* `on_ampdu` - An AMPDU frame has been received.

The `Protocol` class provides several write functions for writing PDU frames over a `factory`:
* `write_aipdu` - Write an AIPDU frame.
* `write_acpdu` - Write an ACPDU frame.
* `write_aapdu` - Write an AAPDU frame.
* `write_adpdu` - Write an ADPDU frame.
* `write_appdu` - Write an APPDU frame.
* `write_aspdu` - Write an ASPDU frame.
* `write_ampdu` - Write an AMPDU frame.