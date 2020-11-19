## General

ChrysaLisp provides multiple terminals:

* GUI Terminal - runs commands from `cmd/` folder in GUI desktop
* TUI Terminal - runs commands from `cmd/` folder in TUI screen

## Terminal 2 (`tui2.lisp`)
This is an alternative terminal the TUI terminal, maintaining the same functionality but extending it in a number of ways.

### Installing
##### Non-Windows
In `./funcs.sh`, in the `boot_cpu_tui` function, replace `apps/termina/tui.lisp` with `apps/terminal/tui2.lisp`
##### Windows
In `./run_tui.bat`, in the last line of the file, replace `apps/termina/tui.lisp` with `apps/terminal/tui2.lisp`

### Usage
```
$ ./run_tui.sh 2
ChrysaLisp Terminal-2 0.1 - experimental
>-h

Switches:
 -h   prints this help
 -x   prints session variables
 -x+  adds value to session (e.g. -x+ name Jane Doe
 -x-  removes value from session (e.g. -x- name)
 -c   re-executes last command

Additioinal Commands:
 ls   List directory content. Usage:
    >ls     ; Lists current working directory files
    >ls arg ; List directory content of arg path

 cd   Change directory (not implemented)

Other:
 @session-var   replaces @session-var with value
   example:
    >-x+ name Jane Doe
    >echo @name ; results in 'echo Jane Doe

>-x
Session vars:
 :cwd -> ../ChrysaLisp
 :lsc ->
 :prompt -> >
>
``` 
