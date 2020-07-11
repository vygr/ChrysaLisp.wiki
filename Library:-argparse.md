## argparse

The `argparse` library that is intended to ease the burden of writing and re-writing argument string parsers for each program. The program defines what arguments it requires and `argparse` will do the heavy lifting to parse input strings. However; because it is not tied _**directly**_ to the command line arguments it can also be used in other situations.

There are three (3) major components of `argparse`:
1. **Parser** - Base construct with built in `help` and `version` handlers (prints to stdout), configurable execution handlers and container of commands and arguments. It also detects invalid arguments in the input string and issues errors automatically.
2. **Commands** - Configurable grouping controls of arguments, not to be confused with Command applications.
3. **Arguments** - Configurable switches in the form of `-f` or `--file` that are attached directly to the Parser or to commands.

Each will be described in progressive detail below. For a quick feel for how to setup `argparse` in a Terminal command take a look at the [head](https://github.com/vygr/ChrysaLisp/blob/master/cmd/head.lisp), [tail](https://github.com/vygr/ChrysaLisp/blob/master/cmd/tail.lisp) or [wc](https://github.com/vygr/ChrysaLisp/blob/master/cmd/wc.lisp) commands included in the ChrysaLisp repo. 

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

>narg something -fw wicked -sw this -tw way -fw comes
("something" "-fw" "wicked" "-sw" "this" "-tw" "way" "-fw" "comes")
```
In our examples above note the following:
* "-h" and "-v" switches (help and version respectively) are automatically generated for you
* The default handlers for these two switches handle printing out the relevant information
* The result of the parse will return arguments given in this case. Later on you will see how to add your own handlers
* Because we have no commands or arguments defined, yet, nothing of any excitement is happening
 
Rather than have the parse results come back to the parse call, you can setup a handler on the parser that will be called regardless of the results of the parse. Change `narg.cmd` to include that callback reference in the `:handler` properties as shown below:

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
  ; Return the parser
  parser)


>narg something -fw wicked -sw this -tw way -fw comes
Called with ("something" "-fw" "wicked" "-sw" "this" "-tw" "way" "-fw" "comes")
nil
```
 
### argparse settings

| setting | description | type | notes |
| ------ | ------------| ----- | ----- |
| :arguments      | Collection of arguments | list | extended with `(add-argument ...)` |
| :commands       | Collection of commands | list | extended with `(add-command ...)` |
| :in_args            | Original string preserved | list | passed in to `(create-argparse ...)` | 
| :application        | Placeholder for app name | string | `(create-argparse ...)` |  
| :version            | Placeholder for version | string | `(create-argparse ...)` | 
| :required          | Does it requires free form input | boolean | not implemented yet |
| :counter    | Max input | integer | count of values passed in for parser |
| :type       | Expected type of argument | keyword symbol | deprecated |
| :validator        | Value validator | function | predefined or supplied validation function |
| :handler          | Handler for results | function | handler function |
| :help              | Placeholder for help text | string | Application help string |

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
