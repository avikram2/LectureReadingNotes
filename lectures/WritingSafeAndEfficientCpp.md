# Title

- Date of Review: 12/26/26
- Source or speaker: Writing Safe and Efficient C++, Bjarne Stroustrup, December 2026 meeting of ACM Princeton Chapter
- Link: https://www.youtube.com/watch?v=PSLhNi1pw3w

## Summary

Writing old-style C++ code yields old-style (awful) performance:
  - Using raw pointers
  - Mixing unsigned and signed values for arithmetic
  - Lots of explicit casting
  - Explicit allocations and deallocations
  - Stick to Class hierarchies
  - C Style
  - Create a lot of threads with shared data


Replace a pointer and a separate count with std::span when you can. 
The caller can pass a whole array or vector without typing its length again.

Use a concept to reject the wrong type at compile time. 
Check the actual value at runtime when it arrives from a file, network, or user.

We should use static-checking to reduce run-time tests. 


A sample program based on the topics in the lecture (type-narrowing, static-checking to reduce errors, interfaces):

```cpp
#include <concepts>
#include <cstdint>
#include <iostream>
#include <limits>
#include <utility>

template<class X>
concept Numeric = std::integral<X> || std::floating_point<X>;
template<std::integral T>
class Number {
    static_assert(std::numeric_limits<T>::digits <= 32);
    T value{};

public:
    constexpr explicit Number(Numeric auto x) { *this = x; }

    constexpr void operator=(Numeric auto x) {
        if constexpr (std::integral<decltype(x)>) {
            if (!std::in_range<T>(x))
                throw "out of range";
        } else {
            if (!(x >= std::numeric_limits<T>::lowest() &&
                  x <= std::numeric_limits<T>::max()))
                throw "out of range";
            if (static_cast<T>(x) != x)
                throw "fraction would be lost";
        }
        value = static_cast<T>(x);
    }

    constexpr T get() const { return value; }
};

int main() {
    using Count = Number<std::uint16_t>;

    constexpr Count good{42};
    // constexpr Count bad{7.8};  // Uncomment later to test a compile error.

    Count n{good.get()};
    auto try_value = [&](auto x) {
        std::cout << x << " -> ";
        try {
            n = x;
            std::cout << "stored " << n.get();
        } catch (const char* reason) {
            std::cout << "rejected (" << reason << "), still " << n.get();
        }
        std::cout << "\n";
    };

    try_value(7.0);
    try_value(7.8);
    try_value(-1);
    try_value(1'000'000);
    try_value(65535u);
    try_value(65536u);
}
```
https://godbolt.org/z/3qcn6ao7r
