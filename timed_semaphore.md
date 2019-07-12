# Name

Defined in header [<nes/timed_semaphore.hpp>](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore.hpp)

```cpp
class timed_semaphore;
```

## Description

`nes::timed_semaphore` is a synchronization primitive that use a resource counter. When trying to [`acquire`](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore-acquire) a resource, the calling thread is blocked until a resource is available. If you don't want to block a thread on [`acquire`](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore-acquire), then use [`try_acquire`](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore-try_acquire) instead. To make a resource available, you have to increment the timed_semaphore counter by calling [`release`](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore-release).
All member functions are thread-safe.

## Member types

Type | Description
-----|------------
`native_handle_type` | The underlying, implementation-defined, representation of a process

## Public Member functions

Function | Description
---------|------------
[`timed_semaphore`](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore-timed_semaphore) | Constructs the timed_semaphore object
[`~timed_semaphore`](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore-~timed_semaphore) | Destroys the timed_semaphore object
`operator=` | Deleted
[`acquire`](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore-acquire) | Waits until a resource is available, then decrements the resource counter
[`try_acquire`](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore-try_acquire) | Checks if a resource is available, and if that is the case decrements the resource counter
[`try_acquire_for`](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore-try_acquire_for) | Checks if a resource is available within a certain delay, and if that is the case decrements the resource counter
[`try_acquire_until`](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore-try_acquire_until) | Checks if a resource is available until a specified time point, and if that is the case decrements the resource counter
[`release`](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore-release) | Increments the resource counter
[`native_handle`](https://github.com/Alairion/not-enough-standards/wiki/timed_semaphore-native_handle) | Returns the underlying, implementation-defined, representation of the timed_semaphore

## Example

```cpp
#include <thread>
#include <array>

#include <nes/semaphore.hpp>

void another_thread(const std::array<std::uint64_t, 8>& data, nes::timed_semaphore& timed_semaphore)
{
    for(std::size_t i{}; i < 8; ++i)
    {
        //Wait until the next resource is available
        timed_semaphore.acquire();
        //It is ready, display it
        std::cout << data[i] << std::endl;
    }
}

int main()
{
    std::array<std::uint64_t, 8> data{0, 1};
    //Two resources are already available, so we create a timed_semaphore with two resource
    nes::timed_semaphore timed_semaphore{2};

    std::thread thread{another_thread, std::cref(data), std::ref(timed_semaphore)};

    for(std::size_t i{2}; i < 8; ++i)
    {
        //Compute something
        data[i] = i * i;
        //Increment the resource counter of the timed_semaphore (unlock the other thread only once)
        timed_semaphore.release();
    }

    if(thread.joinable())
        thread.join();
}
```
