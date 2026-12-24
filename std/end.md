---
symbol: std::end
header: <iterator>
since: C++11
---

Returns an iterator past the last element.

## Usage

```cpp
template<class C>
constexpr auto end(C& c);
```

Also accepts built-in arrays. The returned iterator cannot be dereferenced.

## Time complexity

O(1) for arrays.

## Examples

```cpp
#include <cassert>
#include <iterator>

int v[]{1, 2, 3};
assert(std::distance(std::begin(v), std::end(v)) == 3);
```
