## General
The logging libraries enables logging for Lisp commands, applications and libraries and interacts with the [Logging Service](https://github.com/vygr/ChrysaLisp/wiki/Service:-Logging).

###  Key Concepts
* **Loggers** - the object used to manage messages to the Logging Service
* **Handlers** - defines the characteristics of how log messages are handled
* **Log levels** - define the set of levels (Debug, Info, Warning, Error, Critical) supported by the Logging Service

### Core Aspects
1. _**Anchors**_ - Using a logging anchor, at top level commands and applications, establishes a canonical handler that will be used by any downstream imports that create loggers. All log messages will be directed to the handler defined by the anchor. Establishing an anchor also creates a logger.
2. _**Loggers**_ - Creating a logger, with the exception of the pre-built anchor logger, establishes an object that is used to send logging messages. Loggers do not require the creation or existence of an Anchor although they will use it as a default. Basically loggers can inherit or override which handlers to use during their creation. 

  