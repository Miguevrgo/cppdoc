---
symbol: std::getline
header: <string>
since: C++98
---

Reads characters from a stream into a string.

## Usage

```cpp
std::istream& getline(std::istream& input, std::string& str);
std::istream& getline(std::istream& input, std::string& str, char delim);
```

Replaces the contents of `str` with the characters up to `delim` (by default `'\n'`) or the end of the stream. Discards the delimiter and returns `input`.

## Time complexity

Linear in the number of characters read.

## Examples

```cpp
#include <cassert>
#include <sstream>
#include <string>

std::istringstream input{"port=8080\n"};
std::string key, value;

std::getline(input, key, '=');
std::getline(input, value);
assert(key == "port");
assert(value == "8080");
```
