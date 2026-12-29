---
symbol: std::stack::push
header: <stack>
since: C++98
---

Adds an element to the top of the stack.

## Usage

```cpp
void push(const value_type& value);
void push(value_type&& value); [C++11]
```

Copies or moves `value` into the underlying container using `push_back()`.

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
assert(s.size() == 2);
```
