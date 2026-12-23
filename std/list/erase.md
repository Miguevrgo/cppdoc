---
symbol: std::list::erase
header: <list>
since: C++98
---

Removes one element or a range of elements.

## Usage

```cpp
iterator erase(const_iterator pos);
iterator erase(const_iterator first, const_iterator last);
```

Erases the element at `pos` or the range `[first, last)`. Returns the iterator following the removed elements.

## Time complexity

Linear in the number erased.

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
auto it = v.erase(v.begin());
assert(*it == 2);
assert((v == std::list<int>{2, 3}));
```
