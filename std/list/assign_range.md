---
symbol: std::list::assign_range
header: <list>
since: C++23
---

Replaces the contents with the elements of `rg`.

## Usage

```cpp
template<container-compatible-range<T> R>
void assign_range(R&& rg);
```

Each element of the input range is read once.

## Time complexity

Linear in the old and new sizes.

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
int extra[]{4, 5};
v.assign_range(extra);
assert((v == std::list<int>{4, 5}));
```
