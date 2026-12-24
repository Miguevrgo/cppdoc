---
symbol: std::ftell
header: <cstdio>
since: C++98
---

Returns the current position in a stream.

## Usage

```cpp
long ftell(std::FILE* stream);
```

For a binary stream the result is the byte offset from the beginning. Returns `-1L` on failure.

## Examples

```cpp
#include <cassert>
#include <cstdio>

std::FILE* file = std::tmpfile();
assert(file);
std::fputs("hello", file);
assert(std::ftell(file) == 5);
std::fclose(file);
```
