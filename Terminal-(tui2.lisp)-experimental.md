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
ChrysaLisp Terminal-2 0.6 (experimental)
>-h

ChrysaLisp Terminal-2 0.8 (experimental)

Switches:
 -h   prints this help
 -e   prints session variables
 -e+  adds value to session (e.g. -e+ name Jane Doe
 -e-  removes value from session (e.g. -e- name)
 -c   re-executes last command

Additioinal Commands:

 date - Displays current date and time

 ls - List directory content. Usage:
    >ls     ; Lists current working directory files

 cd - Changes directory. Usage:
    >cd newpath ; Change directory to newpath

 cp     Copies a file (not implemented)

 mkdir - Makes directories. Usage:
    >mkdir path ...      ; Fails if intermediate segment of path does not exist
    >mkdir -p path ...   ; Creates intermediates segments of path if needed

 mv     Moves a file (not implemented)

 pwd - Print current directory. Usage:
    >cd newpath
    >pwd  ; /Users/yourname/newpath

 rm     Remove file or directory (not implemented)

Other:
 @session-var   replaces @session-var with value
   example:
    >-e+ name Jane Doe
    >echo @name ; results in 'echo Jane Doe

>-e+ funk Charlie Rose

>-e ; Your output may look different if you've set new vars
Session vars:
 USER -> me
 HOME -> /Users/me
 PWD -> /Users/me/ChrysaLisp
 HE_VER -> 1
 OS -> Darwin
 CPU -> x86_64
 ABI -> AMD64
 PROMPT -> >
 LASTC -> nil
 PATH -> cmd;apps
 PATH_SEP -> /
 TZ -> EST
 funk -> Charlie Rose

>echo @funk
Charlie Rose
>
``` 
