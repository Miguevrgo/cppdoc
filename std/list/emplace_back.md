---
symbol: std::list::emplace_back
header: <list>
since: C++11
---

Constructs an element in place at the back.

## Usage

```cpp
template<class... Args>
reference emplace_back(Args&&... args);
```

Forwards `args` to the element constructor. Returns a reference to the new element since C++17. Earlier versions return `void`.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <list>
#include <string>

std::list<std::string> v;
v.emplace_back(3, 'a');
assert(v.back() == "aaa");
```
