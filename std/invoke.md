---
symbol: std::invoke
header: <functional>
since: C++17
---

Calls a function object or accesses a member through a pointer.

## Usage

```cpp
template<class F, class... Args>
std::invoke_result_t<F, Args...> invoke(F&& f, Args&&... args);
```

For a pointer to a member, the first argument after `f` identifies the object. Any remaining arguments are passed to the member function.

## Examples

```cpp
#include <cassert>
#include <functional>

struct Item {
    int price;
    int total(int count) const { return price * count; }
};

Item item{5};
assert(std::invoke(&Item::price, item) == 5);
assert(std::invoke(&Item::total, item, 3) == 15);
```
