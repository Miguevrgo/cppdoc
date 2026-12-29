---
symbol: std::queue::push
header: <queue>
since: C++98
---

Adds an element to the back of the queue.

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
#include <queue>

std::queue<int> q;
q.push(1);
q.push(2);

assert(q.back() == 2);
assert(q.front() == 1);
```
