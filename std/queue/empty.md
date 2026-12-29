---
symbol: std::queue::empty
header: <queue>
since: C++98
---

Checks if the queue is empty.

## Usage

```cpp
bool empty() const;
```

Returns `true` if the queue has no elements.

## Time complexity

O(1) with the default container.

## Examples

```cpp
#include <cassert>
#include <queue>

std::queue<int> q;
q.push(42);

while (!q.empty())
    q.pop();

assert(q.empty());
```
