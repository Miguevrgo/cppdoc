---
symbol: std::feof
header: <cstdio>
since: C++98
---

Checks the end-of-file indicator.

## Usage

```cpp
int feof(std::FILE* stream);
```

The indicator is set after a read encounters the end of the stream.

## Examples

```cpp
#include <cassert>
#include <cstdio>

std::FILE* file = std::tmpfile();
assert(file);
assert(std::fgetc(file) == EOF);
assert(std::feof(file));
std::fclose(file);
```
