---
symbol: std::list::end
header: <list>
since: C++98
---

Returns a past-the-end iterator.

## Usage

```cpp
iterator end() noexcept;
const_iterator end() const noexcept;
```

Use it to stop iteration. If the list is empty, `begin() == end()`. Dereferencing `end()` is undefined.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
int sum = 0;
for (auto it = v.begin(); it != v.end(); ++it) {
    sum += *it;
}
assert(sum == 6);
```
