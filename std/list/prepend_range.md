---
symbol: std::list::prepend_range
header: <list>
since: C++23
---

Inserts the elements of `rg` at the front in order.

## Usage

```cpp
template<container-compatible-range<T> R>
void prepend_range(R&& rg);
```

Each element of the input range is read once.

## Time complexity

Linear in the size of the range.

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
int extra[]{4, 5};
v.prepend_range(extra);
assert((v == std::list<int>{4, 5, 1, 2, 3}));
```
