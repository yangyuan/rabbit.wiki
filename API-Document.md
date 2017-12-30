# Built-in Data Types

* `string` UTF-8 string.
* `float64` 64-bit float number.
* `int32` 32-bit signed integer.
* `uint32` 32-bit unsigned integer.
* `int64` 64-bit signed integer.
* `uint64` 64-bit unsigned integer.

All the functions will **not** convert the parameter types automatically.

> For JavaScript, there is no 64-bit integer, the 32-bit integer will be used as a replacement.

# Functions

## Common Functions

#### void log(string text)

Display text (on STDOUT, EOF will be appended). 

#### void sleep(uint32 milliseconds)

Sleep the thread for a while.

#### void press(string key)

Press (down and up) a key by name. Key could be `0-9`, `A-Z`, `F1-F12`

#### void input(string text)

Input text in the current window. 

#### void moveto(uint32 x, uint32 y)

Move the mouse to the corresponding location.

#### void click()

Left-click (down and up) the mouse.

#### void doubleclick();

Double left-click the mouse.

#### void rightclick();

Right-click (down and up) the mouse.

#### (int32, int32) findcolor(uint32 color, uint32 x, uint32 y, uint32 w, uint32 h, double tolerance)

Try to find the color on the window with tolerance (from 0-1, 0 means no tolerance). If the color cannot be found, the return values will be less than 0.

#### int64 findwindow(string window_name, string class_name);

Try to find the window with window name and class name.

## Mouse Functions

#### uint32 mouse_get_cursor()

Get current cursor, if the cursor is system cursor, the cursor ID will be returned. Otherwise, the hash code of the cursor will be returned.

#### uint32 mouse_get_cursor_id()

Get current cursor's ID. If the cursor is not a system cursor, 0 will be returned.

#### uint32 mouse_get_cursor_hash()

Get current cursor's hash code.

## Keyboard Functions

#### void keyboard_press_vkey(uint32 vkey)

Press (down and up) a key by Virtual-Key code. All the codes can be found in [Virtual-Key Codes](https://msdn.microsoft.com/en-us/library/windows/desktop/dd375731)

## Window Functions

#### (int32, int32, int32, int32) window_get_rect(int64 window)

Get the window position as (left, top, width, height).

#### int64 window_find_focus()

Get the current focused window.