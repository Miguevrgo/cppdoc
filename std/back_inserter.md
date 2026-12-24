---
symbol: std::back_inserter
header: <iterator>
since: C++98
---

Creates an output iterator that appends elements with `push_back`.

## Usage

```cpp
template<class Container>
std::back_insert_iterator<Container> back_inserter(Container& c);
```

Each assignment through the iterator inserts one element.

## Time complexity

O(1) to construct the iterator.

## Examples

```cpp
#include <cassert>
#include <iterator>
#include <vector>

std::vector<int> v{1};
auto out = std::back_inserter(v);
*out = 2;
assert(v.back() == 2);
```
