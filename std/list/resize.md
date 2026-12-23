---
symbol: std::list::resize
header: <list>
since: C++98
---

Changes the number of elements to `count`.

## Usage

```cpp
void resize(size_type count);
void resize(size_type count, const T& value);
```

Drops trailing elements when shrinking. When growing, appends default-inserted elements or copies of `value`.

## Time complexity

Linear in the number of elements added or removed.

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
v.resize(5, 9);
assert((v == std::list<int>{1, 2, 3, 9, 9}));
v.resize(2);
assert((v == std::list<int>{1, 2}));
```
