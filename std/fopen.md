---
symbol: std::fopen
header: <cstdio>
since: C++98
---

Opens a file in the specified mode.

## Usage

```cpp
std::FILE* fopen(const char* filename, const char* mode);
```

Returns a null pointer on failure. Modes `r`, `w` and `a` select reading, writing and appending.

## Examples

```cpp
#include <cassert>
#include <cstdio>

if (auto* file = std::fopen("example.txt", "r")) {
    int status = std::fclose(file);
    assert(status == 0);
}
```
