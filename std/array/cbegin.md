---
symbol: std::array::cbegin
header: <array>
since: C++11
---

Returns a constant iterator to the first element.

## Usage

```cpp
const_iterator cbegin() const noexcept;
```

If the array is empty, returns `cend()`.

## Time complexity

O(1)

## Examples

```cpp
#include <array>
#include <cassert>

std::array<int, 3> v{1, 2, 3};
auto it = v.cbegin();
assert(*it == 1);
```
