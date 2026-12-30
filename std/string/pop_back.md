---
symbol: std::string::pop_back
header: <string>
since: C++11
---

Removes the last character from the string.

## Usage

```cpp
void pop_back();
```

The string must not be empty.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <string>

std::string line{"Hello\n"};

if (!line.empty() && line.back() == '\n')
    line.pop_back();

assert(line == "Hello");
```
