---
symbol: std::array::cend
header: <array>
since: C++11
---

Returns a constant past-the-end iterator.

## Usage

```cpp
const_iterator cend() const noexcept;
```

Use it to stop iteration. If the array is empty, `cbegin() == cend()`. Dereferencing `cend()` is undefined.

## Time complexity

O(1)

## Examples

```cpp
#include <array>
#include <cassert>

std::array<int, 3> v{1, 2, 3};
int sum = 0;
for (auto it = v.cbegin(); it != v.cend(); ++it) {
    sum += *it;
}
assert(sum == 6);
```
