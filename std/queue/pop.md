---
symbol: std::queue::pop
header: <queue>
since: C++98
---

Removes the front element of the queue.

## Usage

```cpp
void pop();
```

The queue must not be empty. `pop()` returns nothing, so use `front()` first if you need the value.

## Time complexity

O(1) with the default container.

## Examples

```cpp
#include <cassert>
#include <queue>

std::queue<int> q;
q.push(1);
q.push(2);

int value = q.front();
q.pop();

assert(value == 1);
assert(q.front() == 2);
```
