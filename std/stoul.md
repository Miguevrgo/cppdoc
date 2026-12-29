---
symbol: std::stoul
header: <string>
since: C++11
---

Converts the numeric prefix of a string to `unsigned long`.

## Usage

```cpp
unsigned long stoul(const std::string& str, std::size_t* pos = nullptr, int base = 10);
unsigned long stoul(const std::wstring& str, std::size_t* pos = nullptr, int base = 10);
```

Skips leading whitespace. If `pos` is provided, stores the index of the first unconverted character in `*pos`. A `base` of `0` detects decimal, octal or hexadecimal input.

## Exceptions

`std::invalid_argument` if no conversion is possible. `std::out_of_range` if the result is out of range.

## Examples

```cpp
#include <cassert>
#include <string>

auto color = std::stoul("ff8000", nullptr, 16);
assert(color == 0xff8000UL);
```
