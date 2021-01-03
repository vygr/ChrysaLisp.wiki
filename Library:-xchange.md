The `xchange` library contains data exchanges for various scenarios and outcomes.

* `yaml-data.inc` - Reads YAML data into data structures and writes data structures to YAML files
* `csv-data.inc` - Reads CSV data into data structures and writes data structures to CSV files
* `msg-data.inc` - Serializes data structures to strings and deserializes from strings back to data structures. Used primarily for data exchanges in `(mail-send)` and `(mail-read)`. 

## yaml-data
The `yaml-data` library (`lib/xchange/yaml-data.inc`: is a Basic YAML parser yearning to hit 1.2 parity.

#### Basic YAML Parser Goals
1. Deserialize from YAML lists and maps to ChyrsaLisp list and properties data structures.. **Working**
2. Serialize from ChrysaLisp lists and properties (from `xtras` to YAML lists and maps.. **Working**
3. Support native type conversions (i.e. integers, booleans)... **Working** 
4. Decimals, negatives and DateTime will depend on support in ChrysaLisp... _TODO_
5. Optionally convert YAML map keys to ChrysaLisp keywords (e.g. "yaml_key": to `:yaml_key` )... **Working** 
6. Support Anchors, Aliases and Tags. Not sure about Directives yet... _TODO_
7. Scalability... _TODO_ 

### Reading a YAML file
**Test File Content**
```yaml
#
# YAML Test file for yaml-data
#
---

Defaults: {
  CalDefault: {
    Country: US,
    NoConstraint: [[0, 0]],
    Weekday: [[0, 9], [17, 24]],
    Weekend: [[0, 24]]
  }
}
...
```
**In ChrysaLisp REPL**
```lisp
ChrysaLisp Terminal 1.5
>lisp
ChrysaLisp 1.3
Press ESC/Enter to exit.
(import 'lib/xchange/yaml-data.inc)

; As the read returns a 'document' collection, we are interested in the first one
; yaml-data.inc includes lib/xtras/xtras.inc

(defq y0 (first (yaml-read '../LTEST/test.yaml)))

; Of course you could always use the super-fantastic 'gets-in' collection function
; (defun-bind gets-in (p &rest kws)
  ; (gets-in (collection kw...)) -> value | nil
  ; Returns the value in a nested key structure
  ; where kws is a sequence (list) of keys. Returns nil
  ; if a key is not present

(gets-in y0 :Defaults :CalDefault :Weekday)
(("0" "9") ("17" "24"))
```

### Writing a YAML file
**In ChrysaLisp REPL**
```lisp
ChrysaLisp Terminal 1.5
>lisp
ChrysaLisp 1.3
Press ESC/Enter to exit.
(import 'lib/xchange/yaml-data.inc)

; As the read returns a 'document' collection, we are interested in the first one
; yaml-data.lisp includes lib/xtras/xtras.inc

(defq y0 (first (yaml-read '../LTEST/test.yaml)))

(yaml-write '../LTEST/out.yaml y0)
```

Results are currently written out in block-mode. Flow-mode will be available as an option in future iterations.

```yaml
# Output to YAML example. 
---
Defaults: 
  Caldef: 
    Country:     US
    NoConstraint: 
      -
        - 0
        - 0
    Weekday: 
      -
        - 0
        - 9
      -
        - 17
        - 24
    Weekend: 
      -
        - 0
        - 24
...
```