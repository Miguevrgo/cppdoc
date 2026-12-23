---
symbol: std::array::at
header: <array>
since: C++11
---

Returns a reference to the element at `pos`, with bounds checking.

## Usage

```cpp
reference at(size_type pos);
const_reference at(size_type pos) const;
```

Positions start at zero.

## Exceptions

Throws `std::out_of_range` if `pos >= size()`.

## Time complexity

O(1)

## Examples

```cpp
#include <array>
#include <cassert>
#include <stdexcept>

std::array<int, 3> v{1, 2, 3};
assert(v.at(1) == 2);
v.at(1) = 42;
assert(v[1] == 42);

try {
    v.at(v.size());
    assert(false);
} catch (const std::out_of_range&) {
}
```
