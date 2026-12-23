---
symbol: std::list::sort
header: <list>
since: C++98
---

Sorts the list in place.

## Usage

```cpp
void sort();
template<class Compare>
void sort(Compare comp);
```

Equivalent elements keep their relative order. Iterators and references stay valid.

## Time complexity

Approximately N log N comparisons.

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{3, 1, 2};
v.sort();
assert((v == std::list<int>{1, 2, 3}));
```
