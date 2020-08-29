## yaml-data
Basic YAML parser yearning to hit 1.2 parity.

#### Goals
1. Deserialize from YAML lists and maps to ChyrsaLisp list and properties data structures
2. Serialize from ChrysaLisp lists and properties to YAML lists and maps
3. Support native type conversions (i.e. string "3" to integer). DateTime will depend on support in ChrysaLisp.
4. Optionally convert YAML map keys and values to ChrysaLisp keywords (e.g. `yaml_key: ":yaml_value"` to `:yaml_key :yaml_value`) 
5. Support Anchors, Aliases and Tags. Not sure about Directives yet
6. Scalability 

### Deserialize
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

; Of course you could always use the super-fantastic 'get-in' properties function
; (defun-bind get-in (p &rest kws)
  ; (get-in (properties kw...)) -> value | nil
  ; Returns the value in a nested properties structure
  ; where kws is a sequence (list) of keys. Returns nil
  ; if a key is not present

(get-in y0 "Defaults" "Caldef" "Weekday")
(("0" "9") ("17" "24"))
```
_**Note:**_ Keys in YAML maps are kept as strings in ChyrsaLisp properties... options coming to overcome this!
