---
symbol: std::ferror
header: <cstdio>
since: C++98
---

Checks the error indicator of a stream.

## Usage

```cpp
int ferror(std::FILE* stream);
```

A nonzero result indicates an I/O error. Reaching the end of a file alone is not an error.

## Examples

```cpp
#include <cassert>
#include <cstdio>

std::FILE* file = std::tmpfile();
assert(file);
assert(std::fgetc(file) == EOF);
assert(!std::ferror(file));
std::fclose(file);
```
