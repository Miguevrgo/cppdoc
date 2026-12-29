---
symbol: std::stoi
header: <string>
since: C++11
---

Converts the numeric prefix of a string to `int`.

## Usage

```cpp
int stoi(const std::string& str, std::size_t* pos = nullptr, int base = 10);
int stoi(const std::wstring& str, std::size_t* pos = nullptr, int base = 10);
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
int port = std::stoi("8080/tcp", &pos);

assert(port == 8080);
assert(pos == 4);
assert(std::stoi("ff", nullptr, 16) == 255);
```
