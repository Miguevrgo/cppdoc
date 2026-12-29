---
symbol: std::stack::pop
header: <stack>
since: C++98
---

Removes the top element of the stack.

## Usage

```cpp
void pop();
```

The stack must not be empty. `pop()` returns nothing, so use `top()` first if you need the value.

## Time complexity

O(1) with the default container.

## Examples

```cpp
#include <cassert>
#include <stack>

std::stack<int> s;
s.push(1);
s.push(2);

int value = s.top();
s.pop();

assert(value == 2);
assert(s.top() == 1);
```
