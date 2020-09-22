## yaml-data
There are two aspects to the `yaml-data` library:
1. `lib/yaml-data/yaml-data.lisp`: Basic YAML parser yearning to hit 1.2 parity.
2. `lib/yaml-data/yaml-xchange.lisp`: Lite-weight object to string serializer and string to object deserializer. This is experimental as potential `mail` data structure interchange 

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
  Caldef: {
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
(import 'lib/yaml-data/yaml-data.lisp)

; As the read returns a 'document' collection, we are interested in the first one
; yaml-data.lisp includes lib/xtras/xtras.inc

(defq y0 (first (yaml-read '../LTEST/test.yaml)))

; We get the first map using string map keys

(getp y0 "Defaults")
(:super_clz :clz_properties "Caldef" (:super_clz :clz_properties "Country" "US" "NoConstraint" (("0" "0")) "Weekday" (("0" "9") ("17" "24")) "Weekend" (("0" "24"))))

; As we do with subsequent nested types

(getp (getp y0 "Defaults") "Caldef")
(:super_clz :clz_properties "Country" "US" "NoConstraint" (("0" "0")) "Weekday" (("0" "9") ("17" "24")) "Weekend" (("0" "24")))

(getp (getp (getp y0 "Defaults") "Caldef") "Weekday")
(("0" "9") ("17" "24"))

; Of course you could always use the super-fantastic 'getp-in' properties function
; (defun-bind getp-in (p &rest kws)
  ; (get-in (properties kw...)) -> value | nil
  ; Returns the value in a nested properties structure
  ; where kws is a sequence (list) of keys. Returns nil
  ; if a key is not present

(getp-in y0 "Defaults" "Caldef" "Weekday")
(("0" "9") ("17" "24"))
```
_**Note:**_ Keys in YAML maps are kept as strings in ChyrsaLisp properties... options coming to overcome this!

### Writing a YAML file
**In ChrysaLisp REPL**
```lisp
ChrysaLisp Terminal 1.5
>lisp
ChrysaLisp 1.3
Press ESC/Enter to exit.
(import 'lib/yaml-data/yaml-data.lisp)

; As the read returns a 'document' collection, we are interested in the first one
; yaml-data.lisp includes lib/xtras/xtras.inc

(defq y0 (first (yaml-read '../LTEST/test.yaml)))
(:super_clz :clz_properties "Defaults" (:super_clz :clz_properties "Caldef" (:super_clz :clz_properties "Country" "US" "NoConstraint" (("0" "0")) "Weekday" (("0" "9") ("17" "24")) "Weekend" (("0" "24")))))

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