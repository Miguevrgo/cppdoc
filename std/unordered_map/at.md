---
symbol: std::unordered_map::at
header: <unordered_map>
since: C++11
---

Returns a reference to the value for `key`.

## Usage

```cpp
T& at(const Key& key);
const T& at(const Key& key) const;
```

A missing key is never inserted.

## Exceptions

Throws `std::out_of_range` if the key is absent.

## Time complexity

O(1) on average, O(N) in the worst case.

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_map<int, int> v{{1, 10}, {3, 30}};
v.at(1) = 42;
assert(v.at(1) == 42);
```
