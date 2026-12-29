---
symbol: std::queue::size
header: <queue>
since: C++98
---

Returns the number of elements in the queue.

## Usage

```cpp
size_type size() const;
```

## Time complexity

O(1) with the default container.

## Examples

```cpp
#include <cassert>
#include <queue>

std::queue<int> q;
q.push(1);
q.push(2);
assert(q.size() == 2);

q.pop();
assert(q.size() == 1);
```
