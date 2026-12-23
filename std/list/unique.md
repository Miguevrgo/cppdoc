---
symbol: std::list::unique
header: <list>
since: C++98
---

Removes elements that repeat the preceding element.

## Usage

```cpp
size_type unique();
template<class BinaryPred>
size_type unique(BinaryPred pred);
```

Only consecutive duplicates are removed. Since C++20, returns the number of elements removed. Earlier versions return `void`.

## Time complexity

Linear in the number of elements.

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 1, 2, 3};
auto removed = v.unique();
assert(removed == 1);
assert((v == std::list<int>{1, 2, 3}));
```
