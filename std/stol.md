---
symbol: std::stol
header: <string>
since: C++11
---

Converts the numeric prefix of a string to `long`.

## Usage

```cpp
long stol(const std::string& str, std::size_t* pos = nullptr, int base = 10);
long stol(const std::wstring& str, std::size_t* pos = nullptr, int base = 10);
```

Skips leading whitespace. If `pos` is provided, stores the index of the first unconverted character in `*pos`. A `base` of `0` detects decimal, octal or hexadecimal input.

## Exceptions

`std::invalid_argument` if no conversion is possible. `std::out_of_range` if the result is out of range.

## Examples

```cpp
#include <cassert>
#include <string>

assert(std::stol("-100000") == -100000L);
assert(std::stol("0x100", nullptr, 0) == 256L);
```
