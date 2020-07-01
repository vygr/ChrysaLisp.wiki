## argparse

The `argparse` library that is intended to ease the burden of writing and re-writing argument string parsers for each program. The program defines what arguments it requires and `argparse` will do the heavy lifting to parse input strings. However; because it is not tied _**directly**_ to the command line arguments it can also be used in other situations.

There are three (3) major components of `argparse`:
1. **Parser** - Base construct with built in `help` and `version` handlers (prints to stdout), configurable execution handlers and container of commands and arguments. It also detects invalid arguments in the input string and issues errors automatically.
2. **Commands** - Configurable grouping controls of arguments, not to be confused with Command applications.
3. **Arguments** - Configurable switches in the form of `-f` or `--file` that are attached directly to the Parser or to commands.

Each will be described in progressive detail below. For a quick feel for how to setup `argparse` in a Terminal command take a look at the [head](https://github.com/vygr/ChrysaLisp/blob/master/cmd/head.lisp), [tail](https://github.com/vygr/ChrysaLisp/blob/master/cmd/tail.lisp) or [wc](https://github.com/vygr/ChrysaLisp/blob/master/cmd/wc.lisp) commands included in the ChrysaLisp repo. 