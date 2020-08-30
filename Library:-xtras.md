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

(defun-bind empty? (_)
  ; (empty? form) -> bool
  ; Returns true if form is empty

(defun-bind nempty? (_)
  ; (nempty? form) -> bool
  ; Returns true if form is not empty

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

```
### Properties
Properties are a lite-weight approximation of associative structures (e.g. maps, dictionaries, etc.). It uses the familiar concepts of keys and values.

Keys can be `keywords`, `numbers`, `symbols` or `strings`.

#### Constructing a properties object (examples in REPL)
```lisp
>lisp lib/xtras/xtras.inc
```


### Dictionaries
### Walker
### Miscellaneous 