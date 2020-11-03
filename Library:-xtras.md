## xtras

The `xtras` library provides a smorgasbord of functions for the Lisp programmer. This library is still under construction but there are many useful aspects:
* Simple type testing predicates
* Walkers
* Miscellaneous 

### Predicates
```lisp

(defun-bind numstr? (_)
  ; (numstr? string) -> t | nil
  ; Tests whether string is numeric form

(defun-bind zero? (_)
  ; (zero? num) -> bool
  ; Returns true if argument is equal to zero (0)

(defun-bind one? (_)
  ; (one? num) -> bool
  ; Returns true if argument is equal to one (1)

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

### Walker
### Miscellaneous 