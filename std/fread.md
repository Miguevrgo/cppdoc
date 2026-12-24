---
symbol: std::fread
header: <cstdio>
since: C++98
---

Reads blocks of bytes from a file.

## Usage

```cpp
std::size_t fread(void* ptr, std::size_t size, std::size_t count, std::FILE* stream);
```

Returns the number of complete objects read.

## Examples

```cpp
#include <cassert>
#include <cstdio>

std::FILE* file = std::tmpfile();
assert(file);
std::fputs("abc", file);
std::rewind(file);
char buf[3];
auto n = std::fread(buf, 1, 3, file);
assert(n == 3 && buf[2] == 'c');
std::fclose(file);
```
