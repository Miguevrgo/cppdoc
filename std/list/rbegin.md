---
symbol: std::list::rbegin
header: <list>
since: C++98
---

Returns a reverse iterator to the last element.

## Usage

```cpp
reverse_iterator rbegin() noexcept;
const_reverse_iterator rbegin() const noexcept;
```

If the list is empty, returns `rend()`. Incrementing the iterator moves towards the front.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
auto it = v.rbegin();
assert(*it == 3);
```
