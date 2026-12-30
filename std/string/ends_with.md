---
symbol: std::string::ends_with
header: <string>
since: C++20
---

Checks if the string ends with the given suffix.

## Usage

```cpp
constexpr bool ends_with(basic_string_view<CharT, Traits> sv) const noexcept;
constexpr bool ends_with(CharT ch) const noexcept;
constexpr bool ends_with(const CharT* s) const;
```

Accepts a string view, a single character or a null-terminated string.

## Time complexity

Linear in the length of the suffix.

## Examples

```cpp
#include <cassert>
#include <string>

std::string file{"main.cpp"};

assert(file.ends_with(".cpp"));
assert(file.ends_with('p'));
assert(!file.ends_with(".h"));
```
