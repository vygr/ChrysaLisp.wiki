## General
The logging library, `logservice.inc`, enables logging for Lisp commands, applications and libraries and interacts with the [Logging Service](https://github.com/vygr/ChrysaLisp/wiki/Service:-Logging).

###  Key Concepts
* **Logger** - the object used to manage messages to the Logging Service
* **Handler** - defines the characteristics of how log messages are handled
* **Log level** - define the set of levels (Debug, Info, Warning, Error, Critical) supported by the Logging Service

### Core Aspects
1. _**Anchors**_ - Using a logging anchor, at top level commands and applications, establishes a canonical handler that will be used by any downstream imports that create loggers. All log messages will be directed to the handler defined by the anchor. Establishing an anchor also creates a logger.
2. _**Loggers**_ - Creating a logger, with the exception of the pre-built anchor logger, establishes an object that is used to send logging messages. Loggers do not require the creation or existence of an Anchor although they will use it as a default. Basically loggers can inherit or override which handlers to use during their creation. 

### Anchors
Anchors are established, but not limited to, creation of a common handler by a command or application. This enables downstream, or imported, Lisp module Loggers to inherit the Anchor's handler so log messages from the Anchor and Loggers have a common context.

#### Creating the Anchor handler and Logger
Creating an Anchor requires importing the `lib/logging/loganchor.inc` prior to any other import for the command or application. Here is an example you can run, first create the file `cmd/logsamp.lisp` and paste the following content:

```lisp

;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
; logsamp - an example of logging anchors, handlers and messages
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

; log anchor import
(import "lib/logging/logservice.inc")      ; 1
(defq samplogger (anchor-logger "logsamp"))  ; 2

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
1. This imports the `anchor-logger` function. The key to using anchors is to ensure that any subsequent imports that create Loggers will inherit from the anchor. If additional imports do not have logging enabled then this import can appear after those.
2. The `anchor-logger` function will either create, if this is the first time ever creating this anchor, a default handler configuration and register it with the LOG_SERVICE or will reuse a previously configured handler for "logsamp". See below for the default configuration. This function returns a Logging object ready to be used to log messages. More information about Anchor registrations can be found in [Logging Service](https://github.com/vygr/ChrysaLisp/wiki/Service:-Logging).
3. The `log-info` function sends a log message string to the handler defined by `samplogger`. Other functions for logging can be found in the Loggers section later on this page.

All handlers that are based on files, store the log files in the `ChrysaLisp/logs` folder. Anchor file names are based on the string passed into the `log-anchor` function. Listing the files in that folder shows
```
$ ls -l
-rw-r--r--  1 oxnard  staff  19584 Jan 29 07:15 DEBUG-1611397859485175.log
-rw-r--r--  1 oxnard  staff     60 Jan 23 05:52 applog-1611393686551482.log
-rw-r--r--  1 oxnard  staff   2545 Jan 29 07:15 logdefs.yaml
-rw-r--r--  1 oxnard  staff    272 Jan 29 07:15 logsamp-1611922525073047.log    ; <= THIS IS OUR SAMPLE LOG
-rw-r--r--  1 oxnard  staff      0 Jan 23 04:21 logservice-1611393686551910.log
-rw-r--r--  1 oxnard  staff    373 Jan 23 05:05 repl-1611393686590632.log
-rw-r--r--  1 oxnard  staff    132 Jan 24 04:56 rsbug-1611481016860494.log
-rw-r--r--  1 oxnard  staff      0 Jan 23 04:21 syslog-1611393686552406.log
-rw-r--r--  1 oxnard  staff   1330 Jan 28 04:27 tui2-1611398433900599.log
-rw-r--r--  1 oxnard  staff     56 Jan 23 05:52 wc-1611399170359509.log

; Take a look

$ cat logsamp-1611922525073047.log
Fri Jan 29 12:15:25 UTC 2021 [INFO] :logsamp:logsamp Arguments for logsamp
Fri Jan 29 12:15:25 UTC 2021 [INFO] :logsamp:logsamp Arg 1 = one
Fri Jan 29 12:15:25 UTC 2021 [INFO] :logsamp:logsamp Arg 2 = two
Fri Jan 29 12:15:25 UTC 2021 [INFO] :logsamp:logsamp Arg 3 = three
```

**Default Configuration:**
The configuration for `logsamp` is persisted to the `logdefs.yaml` file that is also in the logs directory. Here are the settings and description:

```
$ cat logdefs.yaml
---
handlers:
  logsamp:                    ; Key derived from string argument to (log-anchor ...)
    type:      :file          ; Defines the handler is a file stream handler, other option is :console 
    level:     :info          ; What is the threshold for log messages. Info shows :info, :warning, :error and :critical messages
    file_name: logsamp        ; What file name to use for messages
    rotate:    true           ; Enable log file rotation
    maxbytes:  10485760       ; Will limit log files to this size
    backups:   10             ; With rotation enabled, will maintain a circular file set of this count
    formatter: :standard      ; Configurable formatter for messages sent to service
...
```
### Loggers
Loggers are established in any module where logging of messages is desired. 

#### Creating the Logger
As noted prior, the creation of a logger, may inherit from an Anchor handler or optionally use other handlers. Creating a Logger requires importing the `lib/logging/logservice.inc`. 

Let's modify our Anchor example to include a 'log aware' library. Presume that the functions of the library 'parse' the command line arguments (just a list).

First create the file `lib/logchld/logchld.inc` and paste the following content:
```lisp
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
; logchld - an example of logger inheriting from Anchor
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

(import "lib/logging/logservice.inc")          ; 1

(defq chldlog (logger "logchld"))    ; 2

(defun cmdline-parse (args)
  ; (somefunc args) -> nil
  ; Parses command line arguments
  (defq
    cmd  (first args)
    flp  (reverse (rest args))
    cnt  1)
  (log-info chldlog "cmdline-parse called")
  (while (defq arg (pop flp))
     (log-info chldlog (str "Arg_" cnt " = " arg))
     (setq cnt (inc cnt))))
```
**Description:**
1. This imports the `logging` functions.
2. The `logger` function will create a logger. The string provided to the argument becomes part of the log message so to easily identify what part of the code it came from.

Rework the `logsamp.lisp` code to include the new library and call its functions. 
```lisp
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
; logsamp - an example of logging anchors, handlers and messages
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

; Non-logging imports
(import "class/lisp.inc")

; log anchor import
(import "lib/logging/logservice.inc")      ; 1
(defq samplogger (anchor-logger "logsamp"))  ; 2

; Child imports modules
(import "lib/logchld/logchld.inc")        ; 3

(defun main ()
  ;initialize pipe details and command args, abort on error
  (log-info samplogger "Starting 'logsamp' and calling 'logchld")
  (when (defq stdio (create-stdio))
    (cmdline-parse (stdio-get-args stdio))))   ; 4
```

Finally, run the command again:

```>logsamp one two three```

We can then inspect the `logsamp.log` file to verify it's working:
```
$ cat logsamp.log
Thu Nov 12 10:04:06 UTC 2020 [INFO] logsamp: Starting 'logsamp' and calling 'logchld
Thu Nov 12 10:04:06 UTC 2020 [INFO] logchld: cmdline-parse called
Thu Nov 12 10:04:06 UTC 2020 [INFO] logchld: Arg_1 = one
Thu Nov 12 10:04:06 UTC 2020 [INFO] logchld: Arg_2 = two
Thu Nov 12 10:04:06 UTC 2020 [INFO] logchld: Arg_3 = three
```
