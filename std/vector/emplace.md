---
symbol: std::vector::emplace
header: <vector>
since: C++11
---

Constructs an element in place before `pos`.

## Usage

```cpp
template<class... Args>
iterator emplace(const_iterator pos, Args&&... args);
```

Forwards `args` to the element constructor and returns an iterator to the new element.

## Time complexity

Linear in the distance from `pos` to `end()`, or in the size of the vector if it reallocates.

## Examples

```cpp
#include <cassert>
#include <string>
#include <vector>

std::vector<std::string> v{"a", "c"};

auto it = v.emplace(v.begin() + 1, 3, 'b');
assert(*it == "bbb");
assert((v == std::vector<std::string>{"a", "bbb", "c"}));
```
