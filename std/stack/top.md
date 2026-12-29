---
symbol: std::stack::top
header: <stack>
since: C++98
---

Returns a reference to the last element pushed onto the stack.

## Usage

```cpp
reference top();
const_reference top() const;
```

The stack must not be empty.

## Time complexity

O(1) with the default container.

## Examples

```cpp
#include <cassert>
#include <stack>

std::stack<int> s;
s.push(1);
s.push(2);

assert(s.top() == 2);
s.top() = 3;
assert(s.top() == 3);
```
