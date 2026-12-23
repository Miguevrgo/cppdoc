---
symbol: std::list::rend
header: <list>
since: C++98
---

Returns a reverse iterator past the first element.

## Usage

```cpp
reverse_iterator rend() noexcept;
const_reverse_iterator rend() const noexcept;
```

Use it to stop reverse iteration. If the list is empty, `rbegin() == rend()`. Dereferencing `rend()` is undefined.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
int sum = 0;
for (auto it = v.rbegin(); it != v.rend(); ++it) {
    sum += *it;
}
assert(sum == 6);
```
