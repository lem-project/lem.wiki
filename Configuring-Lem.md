# Defining key bindings

Let's pretend you want to make `C-s C-w` to search a symbol at point. By default, `C-s` turns on `Isearch` minor mode which has it's own keymap. To do what we need, we have to add a `C-w` key to this keymap like that:

```lisp
(lem:define-key lem.isearch:*isearch-keymap*
   "C-w"
   'lem.isearch:isearch-forward-symbol-at-point)
```