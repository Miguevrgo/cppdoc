---
symbol: std::fclose
header: <cstdio>
since: C++98
---

Closes a file stream.

## Usage

```cpp
int fclose(std::FILE* stream);
```

Flushes buffered output and releases associated resources. Returns zero on success.

## Examples

```cpp
#include <cassert>
#include <cstdio>

std::FILE* file = std::tmpfile();
assert(file);
int status = std::fclose(file);
assert(status == 0);
```
