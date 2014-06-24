**Important to note**

* **Yorick has column-major arrays while Python has row-major arrays!** In other words, in Yorick, the first array index is the "fastest" (contiguous in memory) while in numpy the last array index is the fastest. For example, the 4-d data in Yorick might have shape `(n_x, n_y, n_lambda, n_time)` but in numpy the shape is `(n_time, n_lambda, n_y, n_x)`, e.g., `(<nfiles>, 779, 15, 15)`

* Yorick has 1-based indexing while Python/numpy has 0-based indexing.

* Yorick (at least on Ubuntu) doesn't handle history natively. Do `alias yorick='rlwrap yorick'` to fix this.

**Oddities**

* Any name can be referenced without error! This is insane:
  ```
  > x = blah
  > x
  []
  > double(seriously_not_a_variable)
  0
  ```

* Following the C influence, there are no multiple return values (tuples). Multiple return values 
  are handled as in C: a function defined with `function foo(&bar)` can reassign `bar` and have
  the changes reflect to the caller. (Apparently, with the `&`, the variable is evaluated in the
  caller's scope?)

* You'd think `dimsof(<array>)` would return then dimensions of the array: `[d1, d2, d3, ...]`.
  Instead, the first element is the _number of dimensions_: `[ndim, d1, d2, d3, ...]`.
  Why couldn't you just get this from the length of the return value?

* So far, it seems like Yorick must have poor memory management if DDT had to run on a large
  memory node. The data itself is quite small.