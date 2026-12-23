---
symbol: std::list::append_range
header: <list>
since: C++23
---

Appends the elements of `rg` in order.

## Usage

```cpp
template<container-compatible-range<T> R>
void append_range(R&& rg);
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
v.append_range(extra);
assert((v == std::list<int>{1, 2, 3, 4, 5}));
```
