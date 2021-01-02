# 1. Introduction
If you have not already, please read the [Protocol class](https://github.com/sufst/intermediate-server/wiki/The-Protocol-Handler-Class) wiki page on how the `Protocol` class operates. The intermediate server uses the `Protocol` class for the handling of the protocol itself. The server application sits on top of the `Protocol` class and acts as a manager of `factories` corresponding to all clients currently connected to the intermediate server over the various data-link layers (handled by the different type of `factories`. 

The _How it Operates_ section below aims to explain how the intermediate server manages the different `factories` corresponding to different connection clients (Car or GUI clients), and how it routes the data between them.
# 2. How it Operates