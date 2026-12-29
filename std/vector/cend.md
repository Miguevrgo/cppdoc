---
symbol: std::vector::cend
header: <vector>
since: C++11
---

Returns a const iterator past the last element.

## Usage

```cpp
const_iterator cend() const noexcept;
```

Use it with `cbegin()` to traverse the vector without modifying its elements.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <vector>

std::vector<int> v{1, 2, 3};

int sum = 0;
for (auto it = v.cbegin(); it != v.cend(); ++it)
    sum += *it;

assert(sum == 6);
```
