---
symbol: std::unordered_map::end
header: <unordered_map>
since: C++11
---

Returns a past-the-end iterator.

## Usage

```cpp
iterator end() noexcept;
const_iterator end() const noexcept;
local_iterator end(size_type n);
const_local_iterator end(size_type n) const;
```

Use it to stop iteration. If the unordered_map is empty, `begin() == end()`. Dereferencing `end()` is undefined.

The overloads taking `n` iterate over bucket `n` only.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_map<int, int> v{{1, 10}, {2, 20}, {3, 30}};
int sum = 0;
for (auto it = v.begin(); it != v.end(); ++it) {
    sum += it->second;
}
assert(sum == 60);
```
