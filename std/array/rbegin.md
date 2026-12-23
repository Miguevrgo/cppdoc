---
symbol: std::array::rbegin
header: <array>
since: C++11
---

Returns a reverse iterator to the last element.

## Usage

```cpp
reverse_iterator rbegin() noexcept;
const_reverse_iterator rbegin() const noexcept;
```

If the array is empty, returns `rend()`. Incrementing the iterator moves towards the front.

## Time complexity

O(1)

## Examples

```cpp
#include <array>
#include <cassert>

std::array<int, 3> v{1, 2, 3};
auto it = v.rbegin();
assert(*it == 3);
```
