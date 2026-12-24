---
symbol: std::crbegin
header: <iterator>
since: C++14
---

Returns a constant reverse iterator to the last element.

## Usage

```cpp
template<class C>
constexpr auto crbegin(const C& c);
```

Also accepts built-in arrays.

## Time complexity

O(1) for arrays.

## Examples

```cpp
#include <cassert>
#include <iterator>

int v[]{1, 2, 3};
auto it = std::crbegin(v);
assert(*it == 3);
```
