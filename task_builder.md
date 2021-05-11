# nes::task_builder

Defined in header [<nes/thread_pool.hpp>](thread_pool.hpp)

```cpp
class task_builder;
```

## Description

`nes::task_builder` is the helper class to generate [`nes::task_list`](task_list). Once built a task list is immutable, but reusable.

## Public Member functions

Function | Description
---------|------------
[`task_builder`](task_builder-task_builder) | Creates a new task builder
`~task_builder` | Destroys the task builder
[`operator=`](task_builder-operator=) | Assigns a task builder
[`execute`](task_builder-execute) | Pushes a single task in the task list, without returning a task result
[`invoke`](task_builder-invoke) | Pushes a single task in the task list
[`dispatch`](task_builder-dispatch) | Pushes a task in the task list that will be called multiple times
[`barrier`](task_builder-barrier) | Inserts an execution dependency between all previous tasks and any further tasks
[`checkpoint`](task_builder-checkpoint) | Inserts an checkpoint that will be signaled once all previous tasks are done
[`fence`](task_builder-fence) | Inserts an execution dependency between all previous tasks and any other part of the program
[`build`](task_builder-build) | Build the [`nes::task_list`](task_list) and clear the builder

## Example



### main.cpp

```cpp
#include <iostream>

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

    nes::thread_pool thread_pool{};

    std::cout << "Launching first the work" << std::endl;

    std::future<nes::task_list> future{thread_pool.push(list)};
    std::cout << "Work started" << std::endl;

    checkpoint.wait();
    std::cout << "First task done" << std::endl;

    fence.signal();
    std::cout << "Second task started" << std::endl;

    future.wait(); //Waits for the whole task list to end
    std::cout << "Second task done" << std::endl;

    list = future.get(); //We can get back our task list and reuse it
}
```

### Output

```
Launching first the work
Work started
Second task started
Second task done
```
