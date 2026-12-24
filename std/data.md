---
symbol: std::data
header: <iterator>
since: C++17
---

Returns a pointer to the underlying contiguous storage.

## Usage

```cpp
template<class C>
constexpr auto data(C& c) -> decltype(c.data());
```

Also accepts built-in arrays.

## Time complexity

O(1) for arrays.

## Examples

```cpp
#include <cassert>
#include <iterator>

int v[]{1, 2, 3};
auto ptr = std::data(v);
assert(ptr[1] == 2);
```
