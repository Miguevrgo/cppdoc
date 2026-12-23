---
symbol: std::list::crbegin
header: <list>
since: C++11
---

Returns a constant reverse iterator to the last element.

## Usage

```cpp
const_reverse_iterator crbegin() const noexcept;
```

If the list is empty, returns `crend()`. Incrementing the iterator moves towards the front.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
auto it = v.crbegin();
assert(*it == 3);
```
