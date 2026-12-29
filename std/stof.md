---
symbol: std::stof
header: <string>
since: C++11
---

Converts the numeric prefix of a string to `float`.

## Usage

```cpp
float stof(const std::string& str, std::size_t* pos = nullptr);
float stof(const std::wstring& str, std::size_t* pos = nullptr);
```

Skips leading whitespace. If `pos` is provided, stores the index of the first unconverted character in `*pos`.

## Exceptions

`std::invalid_argument` if no conversion is possible. `std::out_of_range` if the result is out of range.

## Examples

```cpp
#include <cassert>
#include <cstddef>
#include <string>

std::string value{"12.5px"};
std::size_t pos;
float width = std::stof(value, &pos);

assert(width == 12.5f);
assert(value.substr(pos) == "px");
```
