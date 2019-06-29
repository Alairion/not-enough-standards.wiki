# nes::shared_memory

Defined in header [<nes/shared_memory.hpp>](https://github.com/Alairion/not-enough-standards/wiki/shared_memory.hpp)

```cpp
class shared_memory;
```

## Description

`nes::shared_library` represents a shared memory object. On construction, it will create a new, or open an existing, shared memory object. Once a shared memory object is created, its size is fixed to the one given to its constructor. 

A shared memory object is just a named link to a memory segment, shareable between multiple processes.  
The shared memory itself can not be used, it must be mapped into the process private memory. A map is a memory segment within the process private memory that is linked to the shared memory, i.e. a read or write operation on the map will be redirected into the shared memory segment.  
A map have a fixed size and starts at a specified offset within the shared memory segment. (see [`map`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory-map) and [`raw_map`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory-raw_map))

Here is an illustration of how shared memory works:

![Shared memory](https://github.com/Alairion/not-enough-standards/wiki/assets/shared_memory.png)

## Member types

Type | Description
-----|------------
`native_handle_type`  | The underlying, implementation-defined, representation of a shared memory object

## Public Member functions

Function | Description
---------|------------
[`shared_memory`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory-shared_memory) | Create a new, or open an existing, shared memory object
[`~shared_memory`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory-~shared_memory) | Destroys the shared_memory object
[`operator=`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory-operator=) | Assigns the shared memory object
[`map`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory-map) | Maps the shared memory object in the process private memory
[`shared_map`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory-map) | Maps the shared memory object in the process private memory
[`raw_map`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory-raw_map) | Maps the shared memory object in the process private memory using a size defined at runtime
[`shared_raw_map`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory-raw_map) | Maps the shared memory object in the process private memory using a size defined at runtime
[`native_handle`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory-native_handle) | Returns the underlying, implementation-defined, representation of a shared library

## Example

```cpp

```
