---
symbol: std::fgetc
header: <cstdio>
since: C++98
---

Reads one character from a stream.

## Usage

```cpp
int fgetc(std::FILE* stream);
```

Returns the character as an unsigned char converted to int, or `EOF` on failure.

## Examples

```cpp
#include <cassert>
#include <cstdio>

std::FILE* file = std::tmpfile();
assert(file);
std::fputc('A', file);
std::rewind(file);
assert(std::fgetc(file) == 'A');
assert(std::fgetc(file) == EOF);
std::fclose(file);
```
