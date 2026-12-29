---
symbol: std::next_permutation
header: <algorithm>
since: C++98
---

Rearranges the range into the next lexicographic permutation.

## Usage

```cpp
template<class BidirIt>
bool next_permutation(BidirIt first, BidirIt last);

template<class BidirIt, class Compare>
bool next_permutation(BidirIt first, BidirIt last, Compare comp);
```

Returns `true` if a next permutation exists. Otherwise restores the first permutation and returns `false`.

## Time complexity

Linear in the size of the range in the worst case.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <string>

std::string s{"abc"};
int count = 0;

do {
    ++count;
} while (std::next_permutation(s.begin(), s.end()));

assert(count == 6);
assert(s == "abc");
```
