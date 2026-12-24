---
symbol: std::cbegin
header: <iterator>
since: C++14
---

Returns a constant iterator to the first element.

## Usage

```cpp
template<class C>
constexpr auto cbegin(const C& c);
```

Also accepts built-in arrays.

## Time complexity

O(1) for arrays.

## Examples

```cpp
#include <cassert>
#include <iterator>

int v[]{1, 2, 3};
auto it = std::cbegin(v);
assert(*it == 1);
```
