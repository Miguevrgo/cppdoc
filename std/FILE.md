---
symbol: std::FILE
header: <cstdio>
since: C++98
---

Represents a C file stream.

## Definition

```cpp
using FILE = /* implementation-defined */;
```

Access a stream through a pointer returned by `fopen` or `tmpfile`.

## Examples

```cpp
#include <cassert>
#include <cstdio>

std::FILE* file = std::tmpfile();
assert(file);
assert(std::fputs("hello", file) >= 0);
std::fclose(file);
```
