---
symbol: std::crend
header: <iterator>
since: C++14
---

Returns a constant reverse iterator past the first element.

## Usage

```cpp
template<class C>
constexpr auto crend(const C& c);
```

Also accepts built-in arrays. The returned iterator cannot be dereferenced.

## Time complexity

O(1) for arrays.

## Examples

```cpp
#include <cassert>
#include <iterator>

int v[]{1, 2, 3};
assert(std::distance(std::crbegin(v), std::crend(v)) == 3);
```
