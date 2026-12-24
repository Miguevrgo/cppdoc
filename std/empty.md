---
symbol: std::empty
header: <iterator>
since: C++17
---

Checks whether a range is empty.

## Usage

```cpp
template<class C>
constexpr auto empty(const C& c) -> decltype(c.empty());
```

Also accepts built-in arrays.

## Time complexity

O(1) for arrays.

## Examples

```cpp
#include <cassert>
#include <iterator>

int v[]{1, 2, 3};
assert(!std::empty(v));
```
