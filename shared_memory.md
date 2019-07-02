# nes::shared_memory

Defined in header [<nes/shared_memory.hpp>](https://github.com/Alairion/not-enough-standards/wiki/shared_memory.hpp)

```cpp
class shared_memory;
```

## Description

`nes::shared_memory` represents a shared memory object. On construction, it will create a new, or open an existing, shared memory object. Once a shared memory object is created, its size is fixed to the one given to its constructor. 

A shared memory object is just a named link to a memory segment, shareable between multiple processes.  
The shared memory itself can not be used, it must be mapped into the process private memory. A map is a memory segment within the process private memory that is linked to the shared memory, i.e. a read or write operation on the map will be redirected into the shared memory segment.  
A map have a fixed size and starts at a specified offset within the shared memory segment. (see [`nes::shared_memory::map`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory-map))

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
[`native_handle`](https://github.com/Alairion/not-enough-standards/wiki/shared_memory-native_handle) | Returns the underlying, implementation-defined, representation of a shared library

## Example

Here is an example in which we share a variable between two processes.  
`main.cpp` is the main file of the parent process.  
`other.cpp` is the main file of the child process.  
`Output` is the standard output of the parent process.

### main.cpp

```cpp
#include <iostream>

#include <nes/shared_memory.hpp>
#include <nes/process.hpp>

int main()
{
    //Create a new shared memory object which size is 8 octets
    nes::shared_memory memory{"nes_example_shared_memory", sizeof(std::uint64_t)};
    //Map 8 octets starting at offset 0
    //nes::unique_map_t is a std::unique_ptr with a special deleter
    nes::unique_map_t<std::uint64_t> value{memory.map<std::uint64_t>(0)};
    //Use the map as any kind of pointer
    *value = 42;

    //Create the other process
    nes::process other{other_path, nes::process_options::grab_stdout};
    //Read the entire standard output of the child process. (nes::process_options::grab_stdout must be specified on process creation)
    std::cout << other.stdout_stream().rdbuf() << std::endl;

    if(other.joinable())
        other.join();

    //Read value after child execution
    std::cout << "The value in shared memory is: " << *value << std::endl;
}
```

### other.cpp

```cpp
#include <iostream>

#include <nes/shared_memory.hpp>

int main()
{
    //Open the shared memory object. nes::shared_memory_option::constant prevent from read-write mapping
    nes::shared_memory memory{"nes_example_shared_memory", nes::shared_memory_options::constant};
    //Read the value written by the parent process
    std::cout << "Value in shared memory is: " << *memory.map<const std::uint64_t>(0) << std::endl;
    
    std::cout << "Modifying value in shared memory to 2^24..." << std::endl;
    
    //Reopen the shared memory object with read-write access
    nes::shared_memory new_memory{"nes_example_shared_memory"};
    //Change the value of the variable
    *new_memory.map<std::uint64_t>(0) = 16777216;
}
```

### Output

```
Value in shared memory is: 42
Modifying value in shared memory to 2^24...

The value in shared memory is: 16777216
```
