---
symbol: std::list::merge
header: <list>
since: C++98
---

Merges two sorted lists.

## Usage

```cpp
void merge(list& other);
template<class Compare>
void merge(list& other, Compare comp);
```

Both lists must use the same ordering and have equal allocators. The nodes are transferred from `other`, leaving it empty when the lists are distinct.

## Time complexity

Linear in the combined number of elements.

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 3};
std::list<int> other{2, 4};
v.merge(other);

assert(other.empty());
assert((v == std::list<int>{1, 2, 3, 4}));
```
