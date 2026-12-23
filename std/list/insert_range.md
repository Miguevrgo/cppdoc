---
symbol: std::list::insert_range
header: <list>
since: C++23
---

Inserts the elements of `rg` before `pos`.

## Usage

```cpp
template<container-compatible-range<T> R>
iterator insert_range(const_iterator pos, R&& rg);
```

Returns an iterator to the first element inserted, or the position corresponding to `pos` for an empty range.

## Time complexity

O(1) per inserted element.

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
int extra[]{4, 5};
v.insert_range(v.begin(), extra);
assert((v == std::list<int>{4, 5, 1, 2, 3}));
```
