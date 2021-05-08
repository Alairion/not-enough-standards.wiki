# nes::task_fence

Defined in header [<nes/thread_pool.hpp>](thread_pool.hpp)

```cpp
class task_fence;
```

## Description

`nes::task_fence`

## Public Member functions

Function | Description
---------|------------
[`task_fence`](task_fence-task_fence) | Creates a new task fence
[`~task_fence`](task_fence-~task_fence) | Destroys the task fence
[`operator=`](task_fence-operator=) | Assigns a task fence
[`signal`](task_fence-signal) | Signals the fence, allowing the task list to pass through it

## Example



### main.cpp

```cpp
#include <iostream>
#include <mutex>

#include <nes/thread_pool.hpp>

int main()
{
    std::mutex cout_mutex{};
    nes::thread_pool thread_pool{};

    thread_pool.execute([&cout_mutex](std::int32_t i)
    {
        std::lock_guard lock{cout_mutex};
        std::cout << "Execute: " << i << std::endl;
    }, 12);

    std::future<std::int32_t> future = thread_pool.invoke([&cout_mutex](std::int32_t i)
    {
        std::lock_guard lock{cout_mutex};
        std::cout << "Invoke: " << i << std::endl;
        return i * 2;
    }, 42);

    std::lock_guard lock{cout_mutex};
    std::cout << "Invoke result: " << future.get() << std::endl;
}
```

### Possible output

```
Execute: 12
Invoke: 42
Invoke result: 84
```
