## General
The logging libraries enables logging for Lisp commands, applications and libraries and interacts with the [Logging Service](https://github.com/vygr/ChrysaLisp/wiki/Service:-Logging).

###  Key Concepts
* **Loggers** - the object used to manage messages to the Logging Service
* **Handlers** - defines the characteristics of how log messages are handled
* **Log levels** - define the set of levels (Debug, Info, Warning, Error, Critical) supported by the Logging Service

### Core Aspects
1. _**Anchors**_ - Using a logging anchor, at top level commands and applications, establishes a canonical handler that will be used by any downstream imports that create loggers. All log messages will be directed to the handler defined by the anchor. Establishing an anchor also creates a logger.
2. _**Loggers**_ - Creating a logger, with the exception of the pre-built anchor logger, establishes an object that is used to send logging messages. Loggers do not require the creation or existence of an Anchor although they will use it as a default. Basically loggers can inherit or override which handlers to use during their creation. 

### Anchors
Anchors are established, but not limited to, creation of a common handler by a command or application. This enables downstream, or imported, Lisp module Loggers to inherit the Anchor's handler so log messages from the Anchor and Loggers have a common context.

#### Creating the Anchor handler and Logger
Creating an an Anchor requires importing the `lib/logging/loganchor.inc` prior to any other import for the command or application. Here is an example, create the file `cmd/logsamp.lisp` and paste the following content:

```lisp

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
; logsamp - an example of logging anchors, handlers and messages
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

; log anchor import
(import "lib/logging/loganchor.inc")      ; 1
(defq samplogger (log-anchor "logsamp"))  ; 2

; other imports
(import "class/lisp.inc")

(defun main ()
  ;initialize pipe details and command args, abort on error
  (when (defq stdio (create-stdio))
   (defq
     args (stdio-get-args stdio)
     cmd  (first args)
     flp  (reverse (rest args))
     cnt 	1)
   (log-info samplogger (str "Arguments for " cmd)) ; 3
   (while (defq arg (pop flp))
     (log-info samplogger (str "Arg_" cnt " = " arg))
     (setq cnt (inc cnt)))))
```

Save the file and load up the ChrysaLisp TUI (optionally you can run from the GUI Terminal):
```
>logsamp one two three
```

**Description:**
1. This imports the `log-anchor` function. The key to using anchors is to ensure that any subsequent imports that create Loggers will inherit from the anchor. If additional imports do not have logging enabled then this import can appear after those.
2. The `log-anchor` function will either create, if this is the first time ever creating this anchor, a default handler configuration and register it with the LOG_SERVICE or will reuse a previously configured handler for "logsamp". See below for the default configuration. This function returns a Logging object ready to be used to log messages. More information about Anchor registrations can be found in [Logging Service](https://github.com/vygr/ChrysaLisp/wiki/Service:-Logging).
3. The `log-info` function sends a log message string to the handler defined by `samplogger`. Other functions for logging can be found in the Loggers section later on this page.

All handlers that are based on files, store the log files in the `ChrysaLisp/logs` folder. Anchor file names are based on the string passed into the `log-anchor` function. Listing the files in that folder shows
```
$ ls -l
total 24
-rw-r--r--  1 oxnard  staff     0 Oct 30 04:48 applog.log
-rw-r--r--  1 oxnard  staff   376 Nov 11 05:15 logregistry.yaml
-rw-r--r--  1 oxnard  staff   480 Nov 11 05:16 logsamp.log        ; HERE IS OUR NEWLY CREATED FILE
-rw-r--r--  1 oxnard  staff  1815 Nov 11 05:16 logservice.log
-rw-r--r--  1 oxnard  staff     0 Oct 30 04:48 syslog.log

; Take a look

$ cat logsamp.log
Wed Nov 11 10:15:22 UTC 2020 [INFO] logsamp: Arguments for logsamp
Wed Nov 11 10:15:22 UTC 2020 [INFO] logsamp: Arg_1 = one
Wed Nov 11 10:15:22 UTC 2020 [INFO] logsamp: Arg_2 = two
Wed Nov 11 10:15:22 UTC 2020 [INFO] logsamp: Arg_3 = three
```

**Default Configuration:**
The configuration for `logsamp` is persisted to the `logregistry.yaml` file that is also in the logs directory. Here are the settings and description:

```
$ cat logregistry.yaml
---
handlers:
  logsamp:                    ; Key derived from string argument to (log-anchor ...)
    type:      :file          ; Defines the handler is a file stream handler, other option is :console 
    level:     :info          ; What is the threshold for log messages. Info shows :info, :warning, :error and :critical messages
    file_name: "logsamp"      ; What file name to use for messages
    rotate:    true           ; WIP: Enable log file rotation
    maxbytes:  10485760       ; WIP: Will limit log files to this size
    backups:   10             ; WIP: With rotation enabled, will maintain a circular file set of this count
    formatter: :standard      ; WIP: Configurable formatter for messages sent to service
...
```

