---
symbol: std::begin
header: <iterator>
since: C++11
---

Returns an iterator to the first element.

## Usage

```cpp
template<class C>
constexpr auto begin(C& c);
```

Also accepts built-in arrays.

## Time complexity

O(1) for arrays.

## Examples

```cpp
#include <cassert>
#include <iterator>

int v[]{1, 2, 3};
auto it = std::begin(v);
assert(*it == 1);
```
