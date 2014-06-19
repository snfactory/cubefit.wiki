* Following the C influence, there are no multiple return values (tuples). Multiple return values 
  are handled as in C: a function defined with `function foo(&bar)` can make write to `bar` and have
  the changes reflect to the caller. (Apparently, with the `&`, the variable is evaluated in the
  caller's scope?

* You'd think `dimsof(<array>)` would return then dimensions of the array: `[d1, d2, d3, ...]`.
  Instead, the first element is the _number of dimensions_: `[ndim, d1, d2, d3, ...]`.
  Why couldn't you just get this from the length of the return value?