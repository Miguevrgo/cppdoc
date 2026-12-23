---
symbol: std::list::remove_if
header: <list>
since: C++98
---

Removes elements for which `pred` returns `true`.

## Usage

```cpp
template<class Pred>
size_type remove_if(Pred pred);
```

Since C++20, returns the number of elements removed. Earlier versions return `void`.

## Time complexity

Linear in the number of elements.

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 1, 2, 3};
auto removed = v.remove_if([](int x) { return x % 2 == 0; });
assert(removed == 1);
assert((v == std::list<int>{1, 1, 3}));
```
