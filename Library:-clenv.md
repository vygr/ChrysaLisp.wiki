## General

The `clenv` library loads the `.hostenv` configuration created during the `make` and provides access to the variable assignments for callers.

### Usage
```lisp
>lisp lib/clenv/clenv.inc

; Getting value for key
(gets-enval "OS")
"Darwin"
(gets-enval "PWD")
"/Users/me/ChrysaLisp"

; Setting variable for session
(sets-envkvs! "foo" "BAR")
(gets-eval "FOO")
"BAR"

; Setting and saving variable to .hostenv
(exports-keyvals! "PWD" "/Users/someone")
^[ 

>lisp lib/clenv/clenv.inc
(gets-enval "PWD")
"/Users/someone"

```
