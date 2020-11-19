## General

ChrysaLisp provides multiple terminals:

* GUI Terminal - runs commands from `cmd/` folder in GUI desktop
* TUI Terminal - runs commands from `cmd/` folder in TUI screen

## Terminal 2 (`tui2.lisp`)
This is an alternative terminal the TUI terminal, maintaining the same functionality but extending it in a number of ways.

### Using
##### Non-Windows
In `./funcs.sh`, in the `boot_cpu_tui` function, replace `apps/termina/tui.lisp` with `apps/terminal/tui2.lisp`
##### Windows
In `./run_tui.bat`, in the last line of the file, replace `apps/termina/tui.lisp` with `apps/terminal/tui2.lisp`
 
  