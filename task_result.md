# nes::task_result

Defined in header [<nes/thread_pool.hpp>](https://github.com/Alairion/not-enough-standards/wiki/thread_pool.hpp)

```cpp
template<typename T>
class task_result;
```

## Description

`nes::task_result` is an unique non-owning reference over a future stored in a [`nes::task_list`](https://github.com/Alairion/not-enough-standards/wiki/task_list).

`nes::task_checkpoint` is an alias of `nes::task_result<void>`.

## Public Member functions

Function | Description
---------|------------
[`task_result`](https://github.com/Alairion/not-enough-standards/wiki/task_result-task_result) | Creates a new task result
[`~task_result`](https://github.com/Alairion/not-enough-standards/wiki/task_result-~task_result) | Destroys the task result
[`operator=`](https://github.com/Alairion/not-enough-standards/wiki/task_result-operator=) | Assigns a task result
[`get`](https://en.cppreference.com/w/cpp/thread/future/get) | Waits and returns the result (cppreference.com)
[`valid`](https://en.cppreference.com/w/cpp/thread/future/valid) | Checks if the future has a shared state (cppreference.com)
[`wait`](https://en.cppreference.com/w/cpp/thread/future/wait) | Waits for the result to become available (cppreference.com)
[`wait_for`](https://en.cppreference.com/w/cpp/thread/future/wait_for) | Waits for the result, returns if it is not available for the specified timeout duration (cppreference.com)
[`wait_until`](https://en.cppreference.com/w/cpp/thread/future/wait_until) | Waits for the result, returns if it is not available until specified time point has been reached (cppreference.com)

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
