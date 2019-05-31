# nes::shared_library

Defined in header [<nes/shared_library.hpp>](https://github.com/Alairion/not-enough-standards/wiki/shared_library.hpp)

```cpp
class shared_library;
```

## Description

`nes::shared_library` represents a shared library object. It is a wrapper around system-specific function used to load binaries and get addresses of function contained within them. 

`nes::shared_library` can load other binaries, such as shared libraries, and also the calling binary. Once loaded, you can use the `load` function to get addresses of functions you need.

## Member types

Type | Description
-----|------------
`native_handle_type` | The underlying, implementation-defined, representation of a shared library

## Public Member functions

Function | Description
---------|------------
[`shared_library`](https://github.com/Alairion/not-enough-standards/wiki/nes::shared_library::shared_library) | Constructs the shared library object
[`~shared_library`](https://github.com/Alairion/not-enough-standards/wiki/nes::shared_library::~shared_library) | Destroys the shared library object
[`operator=`](https://github.com/Alairion/not-enough-standards/wiki/nes::shared_library::operator=) | Assigns a new handle to the shared library object
[`load`](https://github.com/Alairion/not-enough-standards/wiki/nes::shared_library::load) | Returns a pointer to a function within the shared library
[`native_handle`](https://github.com/Alairion/not-enough-standards/wiki/nes::shared_library::native_handle) | Returns the underlying, implementation-defined, representation of a shared library

## Example

This example show how to load a shared library. In this one the loaded library is Vulkan.

```cpp
#include <nes/shared_library.hpp>
#include <vulkan.h>

//Paths are still platform specific
#if defined(VK_USE_PLATFORM_WIN32_KHR) //Windows
constexpr const char* vulkan_path = "vulkan-1.dll";
#elif defined(VK_USE_PLATFORM_XCB_KHR) || defined(VK_USE_PLATFORM_XLIB_KHR) //Linux
constexpr const char* vulkan_path = "libvulkan.so";
#endif

int main()
{
    //Load the library
    nes::shared_library vulkan_loader{vulkan_path};

    //Get the address of "vkGetInstanceProcAddr" function
    auto vk_get_instance_proc_addr{vulkan_loader.load<PFN_vkGetInstanceProcAddr>("vkGetInstanceProcAddr")};
    if(vulkan_get_instance_proc_addr)
    {
        //Do something with the function you loaded
    }
}
```
