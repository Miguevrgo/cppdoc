---
symbol: std::array::begin
header: <array>
since: C++11
---

Returns an iterator to the first element.

## Usage

```cpp
iterator begin() noexcept;
const_iterator begin() const noexcept;
```

If the array is empty, returns `end()`.

## Time complexity

O(1)

## Examples

```cpp
#include <array>
#include <cassert>

std::array<int, 3> v{1, 2, 3};
auto it = v.begin();
assert(*it == 1);
```
