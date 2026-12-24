---
symbol: std::fseek
header: <cstdio>
since: C++98
---

Changes the file position.

## Usage

```cpp
int fseek(std::FILE* stream, long offset, int origin);
```

`SEEK_SET` measures from the beginning, `SEEK_CUR` from the current position and `SEEK_END` from the end.

## Examples

```cpp
#include <cassert>
#include <cstdio>

std::FILE* file = std::tmpfile();
assert(file);
std::fputs("abc", file);
int status = std::fseek(file, 1, SEEK_SET);
assert(status == 0);
assert(std::fgetc(file) == 'b');
std::fclose(file);
```
