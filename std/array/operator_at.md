---
symbol: std::array::operator[]
header: <array>
since: C++11
---

Returns a reference to the element at `pos`.

## Usage

```cpp
reference operator[](size_type pos);
const_reference operator[](size_type pos) const;
```

Positions start at zero. The index must be less than `size()`.

## Time complexity

O(1)

## Examples

```cpp
#include <array>
#include <cassert>

std::array<int, 3> v{1, 2, 3};
assert(v[1] == 2);
v[1] = 42;
assert(v[1] == 42);
```
