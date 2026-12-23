---
symbol: std::list::remove
header: <list>
since: C++98
---

Removes elements equal to `value`.

## Usage

```cpp
size_type remove(const T& value);
```

Since C++20, returns the number of elements removed. Earlier versions return `void`.

## Time complexity

Linear in the number of elements.

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 1, 2, 3};
auto removed = v.remove(2);
assert(removed == 1);
assert((v == std::list<int>{1, 1, 3}));
```
