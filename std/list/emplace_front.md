---
symbol: std::list::emplace_front
header: <list>
since: C++11
---

Constructs an element in place at the front.

## Usage

```cpp
template<class... Args>
reference emplace_front(Args&&... args);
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
v.emplace_front(3, 'a');
assert(v.front() == "aaa");
```
