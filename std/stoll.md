---
symbol: std::stoll
header: <string>
since: C++11
---

Converts the numeric prefix of a string to `long long`.

## Usage

```cpp
long long stoll(const std::string& str, std::size_t* pos = nullptr, int base = 10);
long long stoll(const std::wstring& str, std::size_t* pos = nullptr, int base = 10);
```

Skips leading whitespace. If `pos` is provided, stores the index of the first unconverted character in `*pos`. A `base` of `0` detects decimal, octal or hexadecimal input.

## Exceptions

`std::invalid_argument` if no conversion is possible. `std::out_of_range` if the result is out of range.

## Examples

```cpp
#include <cassert>
#include <cstddef>
#include <string>

std::size_t pos;
auto offset = std::stoll("-5000000000ms", &pos);

assert(offset == -5000000000LL);
assert(pos == 11);
```
