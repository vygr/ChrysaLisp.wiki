# **Note:** 
The argparse.inc is being deprecated. New usage should: `(import "lib/argparse/argpclz.lisp")` instead.
You can still reference the deprecated information [here](#argparse)

## Command line parsing
When you write a terminal command in ChrysaLisp it is common to setup `stdio` and fetch any arguments passed with the command invocation:

```lisp
; import libraries, etc.
; Declare functions, etc. 
; etc.

(defun main ()
  ;initialize pipe details and command args, abort on error
  (when (defq stdio (create-stdio))
    (defq
      args  (stdio-get-args stdio))
    (print args)))
```

For many simple commands like `echo` you can manage the arguments in your command main or other functions. However; as the complexity of the command argument options increases it becomes more and more complex in managing validations, conversions, etc. by hand. This is where the `argpclz.lisp` library in `lib/argparse/` may benefit you.

## argpclz

The `argpclz` library reduces the burden of parsing the command line arguments. It has configurability to address most command command line parse/verify activities and it is extensible if the command author requires.

There are three (3) primary classes in the library:

1. `argparse` this is the primary class and main 'workhorse'. You commonly create 1 argparse instance for 1 list of argument strings, as is what is returned from `(stdio-get-args)` 
2. `switch` Switches are optional argument handlers although they may also be set as 'required'.
3. `command` Commands are required argument handlers.

Each will be covered in more detail.
 
## argparse

The `argparse` library is intended to ease the burden of writing and re-writing argument string parsers for each program. The program defines what arguments it requires and `argparse` will do the heavy lifting to parse input strings. However; because it is not tied _**directly**_ to the command line arguments it can also be used in other situations.

There are three (3) major components of `argparse`:
1. **argparse** - Base construct with built in `help` and `version` handlers (prints to stdout), configurable execution handlers and container of commands and arguments. It also detects invalid arguments in the input string and issues errors automatically.
2. **commands** - Configurable grouping controls of arguments, not to be confused with Command applications.
3. **arguments** - Configurable switches in the form of `-f` or `--file` that are attached directly to the Parser or to commands.

### The basics
The following is a bare bones example for a command called 'narg' that demonstrates the two built argument switches `-h,--help and -v,--version`. Copy the following as `narg.lisp` to the `cmd/` folder

```lisp
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
; nargs - An argparse example
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

;imports
(import 'class/lisp.inc)
(import 'lib/argparse/argparse.inc)

(defun create-parser (argv)
  ; Create the base parser for the application
  (defq parser (create-argparse (first argv) "v0.1" (rest argv)))
  ; Set one of the main processor fields
  (set-properties parser :help "Demonstrates argparse")
  ; Return the parser
  parser)

; Command entry point
(defun main ()
  ;initialize pipe details and command args, abort on error
  (when (defq stdio (create-stdio))
    (defq ap (create-parser (stdio-get-args stdio)))
    (print (parse ap))))

```
Outcomes:
```lisp
>narg -h
usage: narg [-h] [-v] {} ...

Demonstrates argparse

optional arguments:
    -h,--help                 displays application help and exits
    -v,--version              displays application version and exits

("-h")

>narg -v 
narg  v0.1
("-v")

```
In our examples above note the following:
* "-h" and "-v" switches (help and version respectively) are automatically generated for you
* The default handlers for these two switches handle printing out the relevant information
* Because we have no commands or arguments defined, yet, nothing of any excitement is happening

### Simple arguments

The main parser can have arguments and commands. We can declare an argument to the main parser or any of it's `command` children, described later, in essentially the same way. In addition, rather than have the parse results come back to the parse call, you can setup a handler on the parser that will be called with the results of the parse. Change `narg.cmd` to add an argument `:counter` and include a callback reference in the `:handler` properties as shown below:

```lisp
(defun first-callback (self args)
  (print "Called with " args)
  nil)

(defun create-parser (argv)
  ; Create the base parser for the application
  (defq parser (create-argparse (first argv) "v0.1" (rest argv)))
  ; Set the main processor fields
  (set-properties parser
                  :help "Demonstrates argparse"
                  :handler first-callback)

  ; Include an arbitrary count argument
  (add-argument
    parser
    (set-properties (create-argument
                      '("-c" "--count")
                      "count of lines from bottom of file to display")
                    :validator validate-integer-pos
                    :counter 1
                    :dest :count))

  ; Return the parser
  parser)

>narg -c 10
Called with (:count 10)

>narg -t 10
Error: Unrecognized flag   < "-t" > File: ChrysaLisp(0)

>narg -c foo
Error: Validation: expected positive integer, found  < "foo" > File: ChrysaLisp(0)

```
 
### argparse settings

| setting | description | type | notes |
| ------ | ------------| ----- | ----- |
| :arguments      | Collection of arguments | list | extended with `(add-argument parser argument)` See [arguments](argparse#arguments) below|
| :commands       | Collection of commands | list | extended with `(add-command parser command)`. See [commands](argparse#commands) below|
| :in_args            | Original string preserved | list | passed in to `(create-argparse ...)` | 
| :application        | Placeholder for app name | string | `(create-argparse ...)` |  
| :version            | Placeholder for version | string | `(create-argparse ...)` | 
| :required          | Does it requires free form input | boolean | not implemented yet |
| :counter    | Max input | integer | count of values passed in for parser |
| :validator        | Value validator | function | predefined or supplied validation function. See [validators](argparse#prebuilt-validators) below |
| :handler          | Handler for results | function | handler function |
| :help              | Placeholder for help text | string | Application help string |

## arguments

## commands


### prebuilt validators

Validators are in the form: `(validator-name argparse-object value)`

| function | description |
| -------- | ----------- |
| validate-none | throws exception |
| validate-count | exception if :counter is 0 but input was found. called by other validators |
| validate-string | exception if argument is not a string |
| validate-integer-pos | exception if argument is not a positive integer |
| validate-integer-any | exception if argument is not a positive or negative integer |
| validate-file | exception if nil, empty string or not a string |
| validate-file-exists | exception if file not found |
| validate-file-not-exists | exception if file is found |
