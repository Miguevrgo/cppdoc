---
symbol: std::stack::size
header: <stack>
since: C++98
---

Returns the number of elements in the stack.

## Usage

```cpp
size_type size() const;
```

## Time complexity

O(1) with the default container.

## Examples

```cpp
#include <cassert>
#include <stack>

std::stack<int> s;
s.push(1);
s.push(2);
assert(s.size() == 2);

s.pop();
assert(s.size() == 1);
```
