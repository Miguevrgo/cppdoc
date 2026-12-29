---
symbol: std::vector::cbegin
header: <vector>
since: C++11
---

Returns a const iterator to the first element.

## Usage

```cpp
const_iterator cbegin() const noexcept;
```

The element cannot be modified through the iterator.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <vector>

std::vector<int> v{1, 2, 3};

auto it = v.cbegin();
assert(*it == 1);
assert(*(it + 1) == 2);
```
