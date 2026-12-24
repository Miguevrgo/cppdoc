---
symbol: std::unordered_multimap::begin
header: <unordered_map>
since: C++11
---

Returns an iterator to the first element.

## Usage

```cpp
iterator begin() noexcept;
const_iterator begin() const noexcept;
local_iterator begin(size_type n);
const_local_iterator begin(size_type n) const;
```

If the unordered_multimap is empty, returns `end()`. The iteration order is unspecified.

The overloads taking `n` iterate over bucket `n` only.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_multimap<int, int> v{{1, 10}, {2, 20}, {3, 30}};
auto it = v.begin();
assert(v.contains(it->first));
```
