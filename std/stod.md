---
symbol: std::stod
header: <string>
since: C++11
---

Converts the numeric prefix of a string to `double`.

## Usage

```cpp
double stod(const std::string& str, std::size_t* pos = nullptr);
double stod(const std::wstring& str, std::size_t* pos = nullptr);
```

Skips leading whitespace. If `pos` is provided, stores the index of the first unconverted character in `*pos`.

## Exceptions

`std::invalid_argument` if no conversion is possible. `std::out_of_range` if the result is out of range.

## Examples

```cpp
#include <cassert>
#include <cstddef>
#include <string>

std::size_t pos;
double seconds = std::stod("1.25s", &pos);

assert(seconds == 1.25);
assert(pos == 4);
assert(std::stod("2e3") == 2000.0);
```
