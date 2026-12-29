---
symbol: std::stoull
header: <string>
since: C++11
---

Converts the numeric prefix of a string to `unsigned long long`.

## Usage

```cpp
unsigned long long stoull(const std::string& str, std::size_t* pos = nullptr, int base = 10);
unsigned long long stoull(const std::wstring& str, std::size_t* pos = nullptr, int base = 10);
```

Skips leading whitespace. If `pos` is provided, stores the index of the first unconverted character in `*pos`. A `base` of `0` detects decimal, octal or hexadecimal input.

## Exceptions

`std::invalid_argument` if no conversion is possible. `std::out_of_range` if the result is out of range.

## Examples

```cpp
#include <cassert>
#include <string>

auto bytes = std::stoull("8589934592");
assert(bytes == 8ULL * 1024 * 1024 * 1024);
```
