# Name

Defined in header [<nes/shared_memory.hpp>](https://github.com/Alairion/not-enough-standards/wiki/shared_memory)

```cpp
enum class shared_memory_options : std::uint32_t
{
    none = 0x00,
    constant = 0x01
};
```

## Description

`nes::shared_memory_options` is an enumeration that defines additional flags that can be given to [`nes::shared_memory`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory)'s constructor or to [`nes::shared_memory::map`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory-map) function.


## Values

Name | Description
-----|------------
`none` | No additional parameters, i.e. does nothing
`constant` | A [`nes::shared_memory`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory) opened with this flag can only be mapped for read-only access. A call to [`nes::shared_memory::map`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory-map) with this flag will create a read-only map.

## Example

```cpp
#include <nes/shared_memory.hpp>

int main()
{
    //Create a shared memory object
    nes::shared_memory memory{"somename", sizeof(std::uint32_t)};
    
    //Read-write mapping
    auto map = memory.map<std::uint32_t>(0, nes::shared_memory_options::none);
    *map = 42;

    //Map for read-only
    auto const_map = memory.map<std::uint32_t>(0, nes::shared_memory_options::constant);
    auto value = *const_map; //Ok
    *const_map = 42; //Runtime error

    //Map for read-only
    auto const_map2 = memory.map<const std::uint32_t>(0); //Because the type is constant, nes::shared_memory_options::constant is the default value for "options"
    auto value2 = *const_map2; //Ok
    *const_map2 = 42; //Compile-time error
}
```
