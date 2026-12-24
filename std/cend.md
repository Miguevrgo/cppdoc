---
symbol: std::cend
header: <iterator>
since: C++14
---

Returns a constant iterator past the last element.

## Usage

```cpp
template<class C>
constexpr auto cend(const C& c);
```

Also accepts built-in arrays. The returned iterator cannot be dereferenced.

## Time complexity

O(1) for arrays.

## Examples

```cpp
#include <cassert>
#include <iterator>

int v[]{1, 2, 3};
assert(std::distance(std::cbegin(v), std::cend(v)) == 3);
```
