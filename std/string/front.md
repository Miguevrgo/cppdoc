---
symbol: std::string::front
header: <string>
since: C++11
---

Returns a reference to the first character in the string.

## Usage

```cpp
reference front();
const_reference front() const;
```

The string must not be empty.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <string>

std::string s{"hello"};

assert(s.front() == 'h');
s.front() = 'H';
assert(s == "Hello");
```
