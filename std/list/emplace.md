---
symbol: std::list::emplace
header: <list>
since: C++11
---

Constructs an element in place before `pos`.

## Usage

```cpp
template<class... Args>
iterator emplace(const_iterator pos, Args&&... args);
```

Forwards `args` to the element constructor. Returns an iterator to the new element.

## Time complexity

O(1) per inserted element.

## Examples

```cpp
#include <cassert>
#include <list>
#include <string>

std::list<std::string> v;
v.emplace(v.begin(), 3, 'a');
assert(v.front() == "aaa");
```
