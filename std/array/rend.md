---
symbol: std::array::rend
header: <array>
since: C++11
---

Returns a reverse iterator past the first element.

## Usage

```cpp
reverse_iterator rend() noexcept;
const_reverse_iterator rend() const noexcept;
```

Use it to stop reverse iteration. If the array is empty, `rbegin() == rend()`. Dereferencing `rend()` is undefined.

## Time complexity

O(1)

## Examples

```cpp
#include <array>
#include <cassert>

std::array<int, 3> v{1, 2, 3};
int sum = 0;
for (auto it = v.rbegin(); it != v.rend(); ++it) {
    sum += *it;
}
assert(sum == 6);
```
