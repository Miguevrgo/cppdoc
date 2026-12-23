---
symbol: std::list::reverse
header: <list>
since: C++98
---

Reverses the order of the elements.

## Usage

```cpp
void reverse() noexcept;
```

Relinks the nodes. References and iterators to elements remain valid.

## Time complexity

Linear in the number of elements.

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
v.reverse();
assert((v == std::list<int>{3, 2, 1}));
```
