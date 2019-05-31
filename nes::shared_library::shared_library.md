# nes::shared_library::shared_library

## Functions

```cpp
(1) constexpr shared_library() = default;
(2) explicit shared_library(load_current_t);
(3) explicit shared_library(const std::string& path);
```

1. Construct an empty shared library. A default constructed shared library does not represent any object. You must not call `load` on it.  
2. Construct a shared library that represents the calling binary. It allows you to dynamically access functions within you executable or your shared library using a literal identifier.  
For executable files, you will probably need to change some linker setting in order to export functions' symbols correctly.
3. Construct a shared library that represents the specified binary.

## Parameters

Name | Description
-----|-------------
`path` | An UTF-8 encoded string that represents the relative or absolute path where the binary file is located

## Exceptions

1. Does not throw
2. Throw a `std::runtime_error` if the calling binary can not be loaded as a shared library
3. Throw a `std::runtime_error` if the file can not be found or is not a valid binary file

## Implementation details

2. On Windows, the calling binary is loaded using `GetModuleHandleW(nullptr)`  
On Posix systems, the calling binary is loaded using `dlopen(nullptr, RTLD_NOW)`  
3. On Windows, the library is loaded using `LoadLibraryW(...)`  
On Posix systems, the library is loaded using `dlopen(..., RTLD_NOW)`
