---
symbol: std::shuffle
header: <algorithm>
since: C++11
---

Randomly rearranges the elements in `[first, last)`.

## Usage

```cpp
template<class RandomIt, class URBG>
void shuffle(RandomIt first, RandomIt last, URBG&& g);
```

Uses the random number generator `g` to give each permutation the same probability.

## Time complexity

Linear in the size of the range.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <random>
#include <vector>

std::vector<int> cards{1, 2, 3, 4, 5};
auto original = cards;
std::mt19937 rng{std::random_device{}()};

std::shuffle(cards.begin(), cards.end(), rng);
assert(std::is_permutation(cards.begin(), cards.end(), original.begin()));
```
