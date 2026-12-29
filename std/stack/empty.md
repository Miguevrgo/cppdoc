---
symbol: std::stack::empty
header: <stack>
since: C++98
---

Checks if the stack is empty.

## Usage

```cpp
bool empty() const;
```

Returns `true` if the stack has no elements.

## Time complexity

O(1) with the default container.

## Examples

```cpp
#include <cassert>
#include <stack>

std::stack<int> s;
s.push(42);

while (!s.empty())
    s.pop();

assert(s.empty());
```
