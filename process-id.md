# Name

Defined in header [<nes/process.hpp>](https://github.com/Alairion/not-enough-standards/wiki/process.hpp)

```cpp
class process
{
public:
    struct id{};
}
```

## Description

`nes::process::id` is a trivially copyable type that serves as a unique identifier of a process within the system.

## Non-member functions

```cpp
(1) constexpr bool operator==(process::id lhs, process::id rhs) noexcept;
(2) constexpr bool operator!=(process::id lhs, process::id rhs) noexcept;
(3) constexpr bool operator<(process::id lhs, process::id rhs) noexcept;
(4) constexpr bool operator<=(process::id lhs, process::id rhs) noexcept;
(5) constexpr bool operator>(process::id lhs, process::id rhs) noexcept;
(6) constexpr bool operator>=(process::id lhs, process::id rhs) noexcept;
```

(1) 
(1) 

## Example

```cpp

```
