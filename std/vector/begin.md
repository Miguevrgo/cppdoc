---
symbol: std::vector::begin
header: <vector>
since: C++98
---

Returns an iterator to the first element.

## Usage

```cpp
iterator begin() noexcept;
const_iterator begin() const noexcept;
```

If the vector is empty, `begin() == end()`.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <vector>

std::vector<int> v{1, 2, 3};

auto it = v.begin();
*it = 10;
assert(v.front() == 10);
```
