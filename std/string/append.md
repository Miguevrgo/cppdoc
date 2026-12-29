---
symbol: std::string::append
header: <string>
since: C++98
---

Appends characters to the end of the string.

## Usage

```cpp
basic_string& append(size_type count, CharT ch);
basic_string& append(const basic_string& str);
basic_string& append(const CharT* s, size_type count);
basic_string& append(const CharT* s);
template<class InputIt>
basic_string& append(InputIt first, InputIt last);
```

Returns `*this`, so calls can be chained.

## Time complexity

Typically linear in the number of characters appended, plus `size()` if the string reallocates.

## Examples

```cpp
#include <cassert>
#include <string>

std::string s{"Hello"};

s.append(", ").append("World");
s.append(3, '!');
assert(s == "Hello, World!!!");
```
