---
symbol: std::fflush
header: <cstdio>
since: C++98
---

Flushes buffered output.

## Usage

```cpp
int fflush(std::FILE* stream);
```

Returns zero on success. Passing a null pointer flushes all open output streams.

## Examples

```cpp
#include <cassert>
#include <cstdio>

std::FILE* file = std::tmpfile();
assert(file);
std::fputs("hello", file);
int status = std::fflush(file);
assert(status == 0);
std::fclose(file);
```
