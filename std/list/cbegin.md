---
symbol: std::list::cbegin
header: <list>
since: C++11
---

Returns a constant iterator to the first element.

## Usage

```cpp
const_iterator cbegin() const noexcept;
```

If the list is empty, returns `cend()`.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
auto it = v.cbegin();
assert(*it == 1);
```
