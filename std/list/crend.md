---
symbol: std::list::crend
header: <list>
since: C++11
---

Returns a constant reverse iterator past the first element.

## Usage

```cpp
const_reverse_iterator crend() const noexcept;
```

Use it to stop reverse iteration. If the list is empty, `crbegin() == crend()`. Dereferencing `crend()` is undefined.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
int sum = 0;
for (auto it = v.crbegin(); it != v.crend(); ++it) {
    sum += *it;
}
assert(sum == 6);
```
