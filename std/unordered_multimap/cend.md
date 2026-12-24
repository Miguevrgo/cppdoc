---
symbol: std::unordered_multimap::cend
header: <unordered_map>
since: C++11
---

Returns a constant past-the-end iterator.

## Usage

```cpp
const_iterator cend() const noexcept;
const_local_iterator cend(size_type n) const;
```

Use it to stop iteration. If the unordered_multimap is empty, `cbegin() == cend()`. Dereferencing `cend()` is undefined.

The overloads taking `n` iterate over bucket `n` only.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_multimap<int, int> v{{1, 10}, {2, 20}, {3, 30}};
int sum = 0;
for (auto it = v.cbegin(); it != v.cend(); ++it) {
    sum += it->second;
}
assert(sum == 60);
```
