## xtras

The `xtras` library provides a smorgasbord of functions for the Lisp programmer. This library is still under construction but there are many useful aspects:
* Simple type testing predicates
* Lite weight dictionary (properties)
* Heavy weight dictionary (dict)
* Walkers
* Miscellaneous 

### Predicates
```lisp

(defun-bind nil? (_)
  ; (nil? o) -> bool
  ; Returns true if nil

(defun-bind neg? (_)
  ; (neg? num) -> bool
  ; Returns true if negative number

(defun-bind pos? (_)
  ; (pos? num) -> bool
  ; Returns true if positive number

(defun-bind zero? (_)
  ; (zero? num) -> bool
  ; Returns true if argument is equal to zero (0)

(defun-bind one? (_)
  ; (one? num) -> bool
  ; Returns true if argument is equal to one (1)

(defun-bind odd? (_)
  ; (odd? num) -> bool
  ; Returns true if argument is equal to odd number

(defun-bind even? (_)
  ; Returns true if argument is equal to even number
  ; (even? num) -> bool

(defun-bind neql? (a b)
  ; (neql? value value) -> bool
  ; Returns true if values are not eql

(defun-bind dict? (_)
  ; (dict? form) -> bool
  ; Returns true if argument is a dictionary type (env)

(defun-bind props? (_)
  ; (props? el) -> bool
  ; Returns true if argument is a properties type

(defun-bind seq? (_)
  ; (seq? form) -> bool
  ; Returns true if argument is a sequence type (list or string)

(defun-bind def? (_ &optional e)
  ; (def? sym [env]) -> bool
  ; Returns t if sym is defined in environment
  ; Defaults to current environment if not provided

(defun-bind ndef? (_ &optional e)
  ; (ndef? sym [env]) -> bool
  ; Returns t if sym is not defined in environment

(defun-bind kw? (_)
  ; (kw? el) -> bool
  ; Returns true if argument is a keyword

(defun-bind truthy? (_)
  ; (truthy? el) -> bool
  ; Returns true if either value is not nil or list is not empty

```
### Properties
Properties are a lite-weight approximation of associative structures (e.g. maps, dictionaries, etc.). It uses the familiar concepts of keys and values.

Keys can be `keywords`, `numbers`, `symbols` or `strings`.

#### Constructing a properties object (examples in REPL)
```lisp
>lisp lib/xtras/xtras.inc
(defq p0 (properties :a 0 :b 1 :c 2)) ; Create a properties list with key/value pairs
(:a 0 :b 1 :c 2 :super_clz :clz_properties)

; Getters
(getp p0 :c) ; Fetch the value for key in properties list
2
(getp p0 :d) ; Attempt to fetch non-existent key value returns nil
nil
(getp p0 :d "Not Found") ; Provide a default value to return if key not found
"Not Found"

; Setters
(setp! p0 :c 3) ; Change the value at key ':c'
(:a 0 :b 1 :c 3 :super_clz :clz_properties)
(setp! p0 :d 4) ; Attempt to set a value for a key that does not exist
Error: Key :d does not exist  < (:a 0 :b 1 :c 3 :super_clz :clz_properties) > File: stdin(6)
(setp! p0 :d 4 t) ; If key does not exist, providing 't' adds it
(:a 0 :b 1 :c 3 :super_clz :clz_properties :d 4)
(setsp! p0 :a "a" :b "b" :c 0 :h 9 :z 13) ; Provide multiple key/values to update. Will add key/value if key does not exist
(:a "a" :b "b" :c 0 :super_clz :clz_properties :d 4 :h 9 :z 13)

; Keys can be :keywords "Strings" or numbers
(defq p1 (properties "Food" :editable 1 "One" :two 2))
("Food" :editable 1 "One" :two 2 :super_clz :clz_properties)

; Of course the functions work
(getp p1 "Food")
:editable
(setp! p1 1 "One is good enough")
("Food" :editable 1 "One is good enough" :two 2 :super_clz :clz_properties)

```

### Walker
### Miscellaneous 