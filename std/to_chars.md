---
symbol: std::to_chars
header: <charconv>
since: C++17
---

Writes a number to a character buffer without allocating memory.

## Usage

```cpp
std::to_chars_result to_chars(char* first, char* last, IntegerT value, int base = 10);
std::to_chars_result to_chars(char* first, char* last, FloatT value);
std::to_chars_result to_chars(char* first, char* last, FloatT value, chars_format fmt);
std::to_chars_result to_chars(char* first, char* last, FloatT value,
                              chars_format fmt, int precision);
```

Writes to `[first, last)` without a null terminator. On success, `ptr` points past the last character written. If the buffer is too small, `ec` is `std::errc::value_too_large`.

## Examples

```cpp
#include <cassert>
#include <charconv>
#include <string_view>
#include <system_error>

char buf[8];
auto [ptr, ec] = std::to_chars(buf, buf + sizeof(buf), 255, 16);

assert(ec == std::errc{});
assert(std::string_view(buf, ptr - buf) == "ff");
```
