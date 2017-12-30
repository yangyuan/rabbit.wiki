## Built-in Data Types

* `string` UTF-8 string.
* `float64` 64-bit float number.
* `int32` 32-bit signed integer.
* `uint32` 32-bit unsigned integer.
* `int64` 64-bit signed integer.
* `uint64` 64-bit unsigned integer.

All the functions will **not** convert the parameter types automatically.

> For JavaScript, there is no 64-bit integer, the 32-bit integer will be used as a replacement.

## Functions

#### log(string text)
Display text (on STDOUT, EOF will be appended). 

#### sleep(uint32 milliseconds)
Sleep the thread for a while.

#### press(string key)
Press (down and up) a key by name.