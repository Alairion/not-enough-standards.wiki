# nes::task_list

Defined in header [<nes/thread_pool.hpp>](thread_pool.hpp)

```cpp
class task_list;
```

## Description

`nes::task_list` are opaque handles. To create an actual task list you have to use [`nes::task_builder`](task_builder).

## Public Member functions

Function | Description
---------|------------
[`task_list`](task_list-task_list) | Creates a new, invalid, task list
[`~task_list`](task_list-~task_list) | Destroys the task list
[`operator=`](task_list-operator=) | Assigns a task list

## Example



### main.cpp

```cpp
#include <nes/thread_pool.hpp>

int main()
{
    nes::task_builder builder{};

    builder.dispatch(42, 12, 3, [](std::uint32_t x, std::uint32_t y, std::uint32_t z)
    {
        //Do something
    });

    nes::task_checkpoint checkpoint{builder.checkpoint()}; // Will be signaled once the dispatch is done
    nes::task_fence      fence     {builder.fence()};      // Will blocks before the execute until we signal it

    builder.execute([]()
    {
        //Do something
    });
    
    nes::task_list list{builder.build()};
}
```
