---
symbol: std::list::begin
header: <list>
since: C++98
---

Returns an iterator to the first element.

## Usage

```cpp
iterator begin() noexcept;
const_iterator begin() const noexcept;
```

If the list is empty, returns `end()`.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
auto it = v.begin();
assert(*it == 1);
```
