---
symbol: std::string::at
header: <string>
since: C++98
---

Returns a reference to the character at `pos`, with bounds checking.

## Usage

```cpp
reference at(size_type pos);
const_reference at(size_type pos) const;
```

## Exceptions

`std::out_of_range` if `pos >= size()`.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <stdexcept>
#include <string>

std::string s{"hello"};

s.at(0) = 'H';
assert(s == "Hello");

try {
    (void)s.at(s.size());
    assert(false);
} catch (const std::out_of_range&) {
}
```
