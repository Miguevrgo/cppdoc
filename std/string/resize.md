---
symbol: std::string::resize
header: <string>
since: C++98
---

Changes the size of the string to `count`.

## Usage

```cpp
void resize(size_type count);
void resize(size_type count, CharT ch);
```

Truncates the string if `count < size()`. Otherwise appends copies of `ch`, or `'\0'` if omitted.

## Time complexity

Linear in the number of characters added or removed, plus `size()` if the string reallocates.

## Examples

```cpp
#include <cassert>
#include <string>

std::string s{"abc"};

s.resize(5, '.');
assert(s == "abc..");
s.resize(2);
assert(s == "ab");
```
